---
name: upload-simulator
description: Uploads a complete and validated simulator
license: MIT
compatibility: opencode
metadata:
  audience: user
---

We have to ask for a simulator name

We have to ask the user the simulator username and password they would like to associate with the similator.  This might be ENTIRELY different than their formant login creds, so do not assume anything here.

we should JSON validate the simualtor proposal before uploading using .opencode/skill/sim-proposal-draft-creator/sim_proposal_schema.json

POST /api/simulators

dotenv -e .env -- bash -c 'curl -X POST "$THEOPOLIS_BASE_URL/api/simulators" \
  -H "Authorization: Bearer $FORMANT_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d

Creates a new simulator. The request body should contain the simulator configuration.
Request Body (JSON):
{
  name: string (required, min 1 char),
  enabled: boolean (required),
  isSetup: boolean (required), 
  definition: SimulationProposal (required),
  username: string (required),
  password: string (required),
}
