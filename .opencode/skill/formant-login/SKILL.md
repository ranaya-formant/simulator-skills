---
name: formant-login
description: Logs into Formant and retrieves the latest FORMANT_ACCESS_TOKEN, FORMANT_ORG_ID, and FORMANT_USER_ID
license: MIT
compatibility: opencode
metadata:
  audience: user
---

# Formant Login Skill

This skill logs into your Formant organization using your email and password, retrieves the latest access token, organization ID, and user ID, and prints them. It uses dotenv to load the API base URL from the .env file.

## Prerequisites

- Ensure you have `curl` and `jq` installed.
- Have your Formant email and password ready.

## Steps

1. Ask the user for their Formant email and password.

2. Run the login curl command to get the response:


dotenv -e .env -- bash -c 'curl -X POST "$FORMANT_BASE_URL/v1/admin/auth/login" \
  -H "Authorization: Bearer $FORMANT_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"your-email\",\"password\":\"your-password\"}"

3. Extract the token, org_id, and user_id from the response:

   ```bash
   token=$(echo $response | jq -r '.authentication.accessToken')
   org_id=$(echo $response | jq -r '.authentication.organizationId')
   user_id=$(echo $response | jq -r '.authentication.userId')
   ```

and ovewrite those values in .env file