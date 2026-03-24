# ServiceDesk Plus Ansible Playbooks

This repository contains two Ansible playbooks to manage **ServiceDesk Plus requests** via the API.

---

## 1. Update Request Status

**File:** `update_request_status.yml`  

Updates the status of a request.

**Variables:**

| Variable       | Description |
|----------------|------------|
| `sdp_url`      | Base URL of SDP (e.g., `https://servicedesk.company.com`) |
| `portal`       | Portal path (e.g., `helpdesk`) |
| `api_key`      | Your SDP API Key / OAuth token |
| `request_id`   | ID of the request to update |
| `new_status`   | Target status (`Open`, `In Progress`, `Resolved`, `Closed`) |

---

## 2. Reassign Request to Another Technician

**File:** `reassign_request.yml`  

Reassigns a request to a different technician.

**Variables:**

| Variable               | Description |
|------------------------|------------|
| `sdp_url`              | Base URL of SDP |
| `portal`               | Portal path |
| `api_key`              | SDP API Key / OAuth token |
| `request_id`           | ID of the request |
| `new_technician_email` | Email of the new technician |

---

## 🔹 Using Surveys in Ansible Automation Platform (AAP)

To make these playbooks dynamic:

1. Go to **Templates → Surveys** in AAP.  
2. Add survey questions for each variable:
   - Text box for: `sdp_url`, `portal`, `api_key`, `request_id`, `new_status`, `new_technician_email`  
3. Launch the template → user fills variables at runtime → playbook executes.  

---

### ✅ Notes

- `new_status` and `new_technician_email` must exist in SDP.  
- API Key must have proper permissions to update requests.  
- Debug output shows API response for verification.