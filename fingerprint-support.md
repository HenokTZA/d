# Fingerprint Biometric Support — Device Integration Guide

**Applies to:** Firmware teams, biometric device integrators  
**Scope:** Enrollment, sync, checkin/checkout changes introduced alongside fingerprint scanner support

---

## What Changed

| Area | Before | After |
|------|--------|-------|
| Member biometric storage | `biometric_data` (face template) | `face_id` (face) + `fingerprint_id` (fingerprint) |
| Staff biometric storage | `biometric_data` | `face_id` (face) + `fingerprint_id` (fingerprint) |
| Enrollment request | No `device_type` field | `device_type: "face"` or `"fingerprint"` **required** |
| Sync response field | `biometric_data` | `face_id` + `fingerprint_id` (separate fields) |
| Checkin verification | Match against `face_id` only | Match against `face_id` **or** `fingerprint_id` |
| Enrollment detection | `face_id != null` | `face_id != null OR fingerprint_id != null` |

> **Breaking change:** The sync response no longer returns `biometric_data`. Devices must read `face_id` and/or `fingerprint_id` separately. Firmware update required.

---

## System Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        BIOMETRIC DEVICE                             │
│                                                                     │
│  ┌─────────────┐    ┌──────────────────┐    ┌───────────────────┐  │
│  │ Face Camera │    │ Fingerprint Scan │    │  Local Template   │  │
│  │  (face_id)  │    │ (fingerprint_id) │    │      Store        │  │
│  └──────┬──────┘    └────────┬─────────┘    └────────┬──────────┘  │
│         │                   │                        │             │
│         └──────────┬────────┘              ┌─────────┘             │
│                    │ template              │ face_id               │
│                    │                       │ fingerprint_id        │
└────────────────────┼───────────────────────┼───────────────────────┘
                     │                       │
          ┌──────────▼──────────┐   ┌────────▼────────────┐
          │  POST /update       │   │ POST /incremental-  │
          │  (Enrollment)       │   │ sync / /full-sync   │
          └──────────┬──────────┘   └────────┬────────────┘
                     │                       │
┌────────────────────▼───────────────────────▼───────────────────────┐
│                         GMS SERVER                                  │
│                                                                     │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │ BiometricDeviceService                                      │    │
│  │                                                             │    │
│  │  updateBiometrics()                                         │    │
│  │    device_type == "face"        → write members.face_id     │    │
│  │    device_type == "fingerprint" → write members.fingerprint_id│  │
│  │                                                             │    │
│  │  handleCheckin() / handleCheckout()                         │    │
│  │    hash_equals(face_id, provided)        → ✓ pass           │    │
│  │    hash_equals(fingerprint_id, provided) → ✓ pass           │    │
│  │    neither matches                       → ✗ 422            │    │
│  │                                                             │    │
│  │  sync()                                                     │    │
│  │    returns face_id + fingerprint_id per record              │    │
│  └─────────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│  ┌─────────────────────────────▼──────────────────────────────┐    │
│  │ Database                                                    │    │
│  │  members: face_id (LONGTEXT) | fingerprint_id (LONGTEXT)    │    │
│  │  users:   face_id (LONGTEXT) | fingerprint_id (LONGTEXT)    │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                │                                    │
│  ┌─────────────────────────────▼──────────────────────────────┐    │
│  │ WebSocket Broadcast (biometric.member.update)               │    │
│  │  face_id: "..."                                             │    │
│  │  fingerprint_id: "..."                                      │    │
│  └────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                     │
          ┌──────────▼──────────┐
          │  POST /checkin      │
          │  POST /checkout     │
          └─────────────────────┘
```

---

## Authentication

All device endpoints require a **Device JWT** in the `Authorization: Bearer <token>` header.  
Obtain the token via:

```
POST /gateway/biometrics/getAccessToken
```

The token identifies the device and binds all requests to its `tenant_id` and `branch_id`.

---

## Endpoints

### 1. Enrollment — `POST /gateway/biometrics/update`

Called after a member or staff member successfully scans on the enrollment device. Supports batch updates (up to 10 per call).

#### Request

```json
{
  "members": [
    {
      "member_id": 42,
      "biometric_data": "<template_string>",
      "device_type": "face",
      "enrollment_status": "success",
      "failure_reason": null,
      "similarity_info": null,
      "profile_picture": "<file — multipart only>"
    }
  ],
  "users": [
    {
      "id": 7,
      "biometric_data": "<template_string>",
      "device_type": "fingerprint",
      "enrollment_status": "success",
      "failure_reason": null,
      "similarity_info": null
    }
  ]
}
```

**Field reference**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `members[].member_id` | integer | yes | Must exist in tenant DB |
| `members[].biometric_data` | string | yes (unless `enrollment_status=failed`) | Raw biometric template |
| `members[].device_type` | string | yes (when `biometric_data` present) | `"face"` or `"fingerprint"` |
| `members[].enrollment_status` | string | no | `"success"` or `"failed"` |
| `members[].failure_reason` | string | no | Human-readable reason for failure |
| `members[].similarity_info` | array | no | Matched template similarity data |
| `members[].profile_picture` | file | no | jpeg/png/jpg/gif, max 2 MB |
| `users[].id` | integer | yes | Staff user ID |
| `users[].biometric_data` | string | yes (unless `enrollment_status=failed`) | Raw biometric template |
| `users[].device_type` | string | yes (when `biometric_data` present) | `"face"` or `"fingerprint"` |

**Routing logic**

```
device_type == "face"        → stored in members.face_id / users.face_id
device_type == "fingerprint" → stored in members.fingerprint_id / users.fingerprint_id
```

A member/staff can hold **both** a face template and a fingerprint template simultaneously.

#### Response — 200 OK

```json
{
  "success": true,
  "updated_members": [42],
  "updated_users": [7]
}
```

#### Response — 422 Partial Failure

Returned when some records fail but others succeed:

```json
{
  "message": "Some records could not be updated",
  "errors": ["Member with ID 99 not found"],
  "updated_members": [42],
  "updated_users": []
}
```

---

### 2. Checkin — `POST /gateway/biometrics/checkin`

#### Request

```json
{
  "member_id": 42,
  "biometric_data": "<template_string>",
  "metadata": {
    "synced_at": "2026-05-23T09:14:00Z"
  }
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `member_id` | integer | yes | |
| `biometric_data` | string | no | Omit for manual/receptionist checkins |
| `metadata` | object | no | Include `synced_at` for the actual scan time |

**Verification logic (when `biometric_data` is provided)**

```
hash_equals(member.face_id, biometric_data)        → pass
hash_equals(member.fingerprint_id, biometric_data) → pass
neither matches                                    → 422 "Biometric data does not match"
```

Both face and fingerprint templates are compared independently. The device does not need to declare which type was used — the server tries both.

#### Response — 202 Accepted

```json
{
  "success": true,
  "queued": true
}
```

The checkin is processed asynchronously. The result (allowed/blocked) is delivered via WebSocket on the branch channel.

#### Response — 422 Mismatch

```json
{
  "message": "Biometric data does not match"
}
```

---

### 3. Checkout — `POST /gateway/biometrics/checkout`

Identical request/response shape to `/checkin`. Same dual-field verification applies.

```json
{
  "member_id": 42,
  "biometric_data": "<template_string>",
  "metadata": {
    "synced_at": "2026-05-23T17:45:00Z"
  }
}
```

---

### 4. Incremental Sync — `POST /gateway/biometrics/incremental-sync`
### 5. Full Sync — `POST /gateway/biometrics/full-sync`

#### Request

```json
{
  "page": 1,
  "per_page": 100,
  "is_staff": false
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `page` | integer | no | Default `1` |
| `per_page` | integer | no | Default `100`, max `1000` |
| `is_staff` | boolean | no | `true` = staff only, `false` = members only, omit = both |

Incremental sync only returns records where `synced_at IS NULL` (i.e., not yet downloaded by any device). Full sync returns all records regardless.

#### Response — 200 OK

```json
{
  "success": true,
  "data": [
    {
      "id": 42,
      "name": "Arogya Dhaubhadel",
      "face_id": "<face_template_string_or_null>",
      "fingerprint_id": "<fingerprint_template_string_or_null>",
      "status": "active",
      "is_staff": false
    },
    {
      "id": 7,
      "name": "Jane Staff",
      "face_id": "<face_template_or_null>",
      "fingerprint_id": "<fingerprint_template_or_null>",
      "status": "active",
      "is_staff": true
    }
  ],
  "meta": {
    "current_page": 1,
    "per_page": 100,
    "total": 312,
    "last_page": 4,
    "from": 1,
    "to": 100
  }
}
```

**Important:** `face_id` and `fingerprint_id` are returned as separate fields. Either or both may be `null` if that biometric type has not been enrolled. Devices should store whichever fields are non-null and use them for local matching.

> **Migration note:** The old `biometric_data` field is gone from this response. Any firmware that reads `biometric_data` from the sync payload must be updated to read `face_id` and/or `fingerprint_id`.

---

## WebSocket Event — `biometric.member.update`

Fired on `tenant.{tenantId}.branch.{branchId}` after enrollment completes.

```json
{
  "tenant_id": 1,
  "branch_id": 3,
  "face_id": "<face_template_or_null>",
  "fingerprint_id": "<fingerprint_template_or_null>",
  "timestamp": "2026-05-23T09:00:00+00:00",
  "is_staff": false,
  "member": {
    "id": 42,
    "name": "Arogya Dhaubhadel",
    "status": "active"
  },
  "data": {
    "source": "update-biometric",
    "device_serial": "enroll-001"
  }
}
```

Devices listening on the branch channel should update their local template store when this event arrives so they don't have to wait for the next sync cycle.

---

## Enrollment Flow (Happy Path)

```
Device                          GMS Server                     DB
  │                                 │                           │
  │  POST /update                   │                           │
  │  members[0].device_type="face"  │                           │
  │  members[0].biometric_data=T    │                           │
  │─────────────────────────────────▶                           │
  │                                 │  UPDATE members           │
  │                                 │  SET face_id = T          │
  │                                 │─────────────────────────▶ │
  │                                 │  SET synced_at = NULL     │
  │                                 │─────────────────────────▶ │
  │  200 { updated_members: [42] }  │                           │
  │◀─────────────────────────────── │                           │
  │                                 │                           │
  │  [WebSocket push to branch]     │                           │
  │  biometric.member.update        │                           │
  │◀─────────────────────────────── │                           │
```

---

## Checkin Flow (Dual-Biometric Verification)

```
Device                          GMS Server                     Queue / Job
  │                                 │                               │
  │  POST /checkin                  │                               │
  │  member_id=42                   │                               │
  │  biometric_data=T               │                               │
  │─────────────────────────────────▶                               │
  │                                 │  SELECT face_id,              │
  │                                 │         fingerprint_id        │
  │                                 │  WHERE id=42                  │
  │                                 │                               │
  │                                 │  hash_equals(face_id, T)?     │
  │                                 │    YES → proceed              │
  │                                 │    NO  → hash_equals(         │
  │                                 │            fingerprint_id, T)?│
  │                                 │              YES → proceed    │
  │                                 │              NO  → 422        │
  │                                 │                               │
  │                                 │  dispatch ProcessCheckinJob   │
  │                                 │───────────────────────────────▶
  │  202 { queued: true }           │                               │
  │◀─────────────────────────────── │                               │
  │                                 │           Job processes       │
  │  [WebSocket: checkin result]    │◀──────────────────────────────│
  │◀─────────────────────────────── │                               │
```

---

## Database Schema (Tenant DB)

### `members` table — relevant columns

| Column | Type | Notes |
|--------|------|-------|
| `face_id` | LONGTEXT NULL | Face recognition template |
| `fingerprint_id` | LONGTEXT NULL | Fingerprint template — **new** |
| `enrollment_date` | DATETIME NULL | Set on first enrollment of either type |
| `enrollment_metadata` | JSON NULL | Status, failure reason, similarity info |
| `synced_at` | DATETIME NULL | Cleared when template changes; set when device downloads via sync |

`biometric_data` has been **removed**.

### `users` table — relevant columns

| Column | Type | Notes |
|--------|------|-------|
| `face_id` | LONGTEXT NULL | Renamed from `biometric_data` |
| `fingerprint_id` | LONGTEXT NULL | Fingerprint template — **new** |
| `enrollment_metadata` | JSON NULL | Status, failure reason, similarity info |

---

## Enrollment Status Detection

A member/staff is considered **enrolled** if `face_id IS NOT NULL OR fingerprint_id IS NOT NULL`.

Both templates are independent — enrolling a fingerprint does not overwrite an existing face template.

---

## Frequently Asked Questions

**Q: Does the device need to tell the server which type of biometric it's sending during checkin?**  
A: No. The server checks the provided template against both `face_id` and `fingerprint_id` automatically. If either matches, the checkin proceeds.

**Q: Can a member have both face and fingerprint enrolled?**  
A: Yes. Both fields are independent. Enroll face with `device_type: "face"` and fingerprint with `device_type: "fingerprint"` in separate `/update` calls.

**Q: What happens if I omit `device_type` in the enrollment request?**  
A: The request will fail validation with a 422. `device_type` is required whenever `biometric_data` is present.

**Q: Do I need to update firmware for face-only devices?**  
A: Yes, because the sync response has changed. `biometric_data` is gone; replace all reads with `face_id`. The `fingerprint_id` field can be ignored for face-only devices (it will be `null` for members who haven't enrolled fingerprints).

**Q: Will old templates already stored as `face_id` continue to work?**  
A: Yes. All existing `face_id` data is preserved. The migration only drops the redundant `biometric_data` column (which was a duplicate of `face_id`) and adds `fingerprint_id`.
