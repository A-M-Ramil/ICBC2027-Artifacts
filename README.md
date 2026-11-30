# ICBC 2027 Artifacts: Symbolic Verification and Empirical Security Evaluation
This repository contains the artifacts that support the security and performance claims of our ICBC 2027 submission. It holds:

1. The ProVerif models of the six protocols, the script that verifies them and runs mutation testing, and the outputs of that run.
2. The evaluation rig that deploys the smart contracts to a local chain, attacks them, and measures gas, latency and throughput, together with the outputs of its two runs.

### Repository structure
```
ICBC2027-Artifacts/
├── ProVerif/
│   ├── Scripts/                  # ProVerif models (.pv) and run_all.py
│   └── Results/                  # terminal screenshots (.png) and the run log (.log)
└── rig/
    ├── icbc_rig_v5_FINAL.py      # evaluation rig
    ├── Automine/                 # automine run: screenshots (.png), results (.json), log (.log)
    └── Block-2-Time/             # 2-second block run: screenshots (.png), results (.json), log (.log)

```

## 1. ProVerif verification
Contents of `ProVerif/Scripts/`

| **File**	| **Protocols**	| **What it covers** |
| :--- | :---: | ---: |
| `p1_human_registration.pv` |	P1 |	Human DID registration: registrar gate, identity-verification gate, secrecy of keys and of the government ID |
| `p2_agent_registration.pv`	 |	P2 |		Agent registration: owner authorization, agent key consent |	
| `p345_credential_lifecycle.pv`	| P3, P4, P5	| Credential issuance, presentation and revocation: injective agreement (replay), issuer authenticity, revocation| 
| `p6_delegation_execution.pv`	| P6	| Delegated execution: delegation, agent signature, owner-only revocation, no execution after revocation or expiry, registered-agent gate| 
| `run_all.py`	| all	| Runs every model, then performs mutation testing | 


## 2. Evaluation rig
`icbc_rig_v5_FINAL.py` deploys the five compiled contracts to a fresh local Anvil node and runs four experiments through live JSON-RPC transactions.

| **Folder**	| **Anvil mode**	| **Purpose** |
| :--- | :---: | ---: |
| Automine/	 | anvil (each transaction mined on arrival)	 | Isolates the system's own processing cost |
| Block-2-Time/	 | anvil --block-time 2	 | Matches the 2-second block time of OP Stack L2s and shows user-facing latency |

## 3. Contents of Automine/ and Block-2-Time/
| **File type**	| **Content**| 
| :--- | ---: |
| `.json`	| All results of the run: environment, deployment gas, gas profile, security scenarios (blocked and control counts, observed revert reason), latency statistics (mean, median, SD, p95), scaling statistics | 
| `.log`	| The full terminal output of the same run | 
| `.png`	| Terminal screenshots of the same run | 
