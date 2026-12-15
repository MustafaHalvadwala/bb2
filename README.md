# Loan Application Management System

## Hyperledger Fabric Practical

### Problem Statement

Develop a Hyperledger Fabric chaincode to manage loan applications using sample data.

The system must:

1. Record each application with a unique Application ID, Applicant ID, requested amount, and initial status `Pending`.
2. Allow only authorised bank officers to approve or reject pending applications.
3. Retrieve the current application status and decision history using the Application ID.

---

## 1. Technologies Used

- Ubuntu on WSL 2
- Docker and Docker Compose
- Hyperledger Fabric
- Hyperledger Fabric CA
- JavaScript
- Node.js

## 2. Project Structure

Create the project inside the `fabric-samples` directory:

```text
fabric-samples/
├── loan-chaincode/
│   ├── index.js
│   └── package.json
└── test-network/
```

The `index.js` file contains the smart contract. The `package.json` file contains the Node.js dependencies required by the chaincode.

```bash
nano index.js
```

```JavaScript

'use strict';

const { Contract } = require('fabric-contract-api');

class LoanContract extends Contract {

    // 1. Create a new loan application
    async CreateLoanApplication(ctx, applicationID, applicantID, requestedAmount) {

        // Check whether ID already exists
        const data = await ctx.stub.getState(applicationID);

        if (data && data.length > 0) {
            throw new Error('Application already exists');
        }

        // Check amount
        const amount = Number(requestedAmount);

        if (!Number.isFinite(amount) || amount <= 0) {
            throw new Error('Invalid loan amount');
        }

        // Create loan application
        const loan = {
            applicationID: applicationID,
            applicantID: applicantID,
            requestedAmount: amount,
            status: 'Pending',

            decisionHistory: [{
                action: 'Submitted',
                status: 'Pending',
                by: ctx.clientIdentity.getID(),
                txId: ctx.stub.getTxID()
            }]
        };

        // Save application to blockchain
        await ctx.stub.putState(
            applicationID,
            Buffer.from(JSON.stringify(loan))
        );

        return JSON.stringify(loan);
    }


    // 2. Approve a loan
    async ApproveLoan(ctx, applicationID) {
        return this._changeStatus(ctx, applicationID, 'Approved');
    }


    // 3. Reject a loan
    async RejectLoan(ctx, applicationID) {
        return this._changeStatus(ctx, applicationID, 'Rejected');
    }


    // Common function for approval and rejection
    async _changeStatus(ctx, applicationID, newStatus) {

        // Check bank officer authorization
        if (!ctx.clientIdentity.assertAttributeValue('role', 'bankOfficer')) {
            throw new Error('Only bank officers can approve or reject loans');
        }

        // Get existing loan
        const loan = await this._getLoan(ctx, applicationID);

        // Only pending applications can be decided
        if (loan.status !== 'Pending') {
            throw new Error('Application is already decided');
        }

        // Update status
        loan.status = newStatus;

        // Add decision to history
        loan.decisionHistory.push({
            action: newStatus,
            status: newStatus,
            by: ctx.clientIdentity.getID(),
            txId: ctx.stub.getTxID()
        });

        // Save updated loan
        await ctx.stub.putState(
            applicationID,
            Buffer.from(JSON.stringify(loan))
        );

        return JSON.stringify(loan);
    }


    // Common function to get loan data
    async _getLoan(ctx, applicationID) {

        const data = await ctx.stub.getState(applicationID);

        if (!data || data.length === 0) {
            throw new Error('Loan application not found');
        }

        return JSON.parse(data.toString());
    }


    // 4. Get loan application details
    async GetLoanApplication(ctx, applicationID) {

        const loan = await this._getLoan(ctx, applicationID);

        return JSON.stringify(loan);
    }


    // 5. Get decision history
    async GetDecisionHistory(ctx, applicationID) {

        const loan = await this._getLoan(ctx, applicationID);

        return JSON.stringify(loan.decisionHistory);
    }
}


// Export contract
module.exports.contracts = [LoanContract];
```

```bash
nano package.json
```

```JSON
{
  "name": "loan-chaincode",
  "version": "1.0.0",
  "description": "Loan Application Management System",
  "main": "index.js",
  "license": "Apache-2.0",
  "dependencies": {
    "fabric-contract-api": "^2.5.0",
    "fabric-shim": "^2.5.0"
  }
}
```

## 3. Chaincode Functions

| Function | Purpose |
|---|---|
| `CreateLoanApplication()` | Creates a loan application with status `Pending`. |
| `ApproveLoan()` | Approves a pending application. Only a bank officer can call it. |
| `RejectLoan()` | Rejects a pending application. Only a bank officer can call it. |
| `GetLoanApplication()` | Retrieves the complete loan application. |
| `GetDecisionHistory()` | Retrieves the application's submission and decision history. |
| `_changeStatus()` | Internal helper used by approval and rejection. |
| `_getLoan()` | Internal helper used to read and validate an application. |

### Application Data Format

```json
{
  "applicationID": "APP001",
  "applicantID": "USER001",
  "requestedAmount": 50000,
  "status": "Pending",
  "decisionHistory": [
    {
      "action": "Submitted",
      "status": "Pending",
      "by": "applicant identity",
      "txId": "transaction-id"
    }
  ]
}
```

### Access Control

The chaincode uses Attribute-Based Access Control (ABAC). Before approving or rejecting an application, it checks whether the submitting identity has this certificate attribute:

```text
role=bankOfficer
```

The attribute is registered with the `:ecert` suffix so that it is included in the user's enrollment certificate.

---

## 4. Install Hyperledger Fabric prerequisites

Step 1: Update Ubuntu and install prerequisites

```bash
sudo apt update && sudo apt install -y curl git nodejs npm
```

Step 2: Create a working directory

```bash
mkdir -p ~/fabric
cd ~/fabric
```

Step 3: Download the Fabric installation script

```bash
curl -sSLO https://raw.githubusercontent.com/hyperledger/fabric/main/scripts/install-fabric.sh
```

Step 4: Give execution permission:

```bash
chmod +x install-fabric.sh
```

Step 5: Install Hyperledger Fabric

```bash
./install-fabric.sh
```

Step 6: Verify Fabric installation

```bash
cd ~/fabric-samples/test-network
```

## 5. Start the Fabric Network Using Fabric CA

Stop any previous test network:

```bash
./network.sh down
```

Start the network and create the channel `mychannel` using Certificate Authorities:

```bash
./network.sh up createChannel -ca -c mychannel
```

The test network starts the peers and ordering service, and creates the channel.

## 6. Deploy the Loan Chaincode

Run this command from the `test-network` directory:

```bash
./network.sh deployCC -ccn loancc -ccp ../loan-chaincode -ccl javascript -c mychannel
```

Command options:

- `deployCC`: deploys chaincode to a channel.
- `-ccn loancc`: sets the chaincode name to `loancc`.
- `-ccp ../loan-chaincode`: specifies the chaincode folder.
- `-ccl javascript`: selects JavaScript as the chaincode language.
- `-c mychannel`: specifies the channel.

A successful deployment should report that the chaincode definition was committed to `mychannel`.

---

## 7. Register an Authorised Bank Officer Using Fabric CA

Run the following commands from the `test-network` directory.

### Step 1: Set the Fabric CA environment

```bash
export PATH=${PWD}/../bin:${PWD}:$PATH
export FABRIC_CFG_PATH=${PWD}/../config/
export FABRIC_CA_CLIENT_HOME=${PWD}/organizations/peerOrganizations/org1.example.com/
```

### Step 2: Register the bank officer

```bash
fabric-ca-client register \
  --caname ca-org1 \
  --id.name officer1 \
  --id.secret officer1pw \
  --id.type client \
  --id.affiliation org1 \
  --id.attrs 'role=bankOfficer:ecert' \
  --tls.certfiles "${PWD}/organizations/fabric-ca/org1/tls-cert.pem"
```

### Step 3: Enrol the bank officer

```bash
fabric-ca-client enroll \
  -u https://officer1:officer1pw@localhost:7054 \
  --caname ca-org1 \
  -M "${PWD}/organizations/peerOrganizations/org1.example.com/users/officer1@org1.example.com/msp" \
  --tls.certfiles "${PWD}/organizations/fabric-ca/org1/tls-cert.pem"
```

### Step 4: Copy the organisation's MSP configuration

```bash
cp "${PWD}/organizations/peerOrganizations/org1.example.com/msp/config.yaml" \
   "${PWD}/organizations/peerOrganizations/org1.example.com/users/officer1@org1.example.com/msp/config.yaml"
```

The bank officer identity is now enrolled with the `role=bankOfficer` attribute.

---

## 8. Set the Peer CLI Environment

The following commands also run from the `test-network` directory. Initially, use the Org1 administrator identity to submit a loan application.

```bash
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_LOCALMSPID=Org1MSP

export CORE_PEER_TLS_ROOTCERT_FILE=${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt

export CORE_PEER_MSPCONFIGPATH=${PWD}/organizations/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp

export CORE_PEER_ADDRESS=localhost:7051
```

Set the TLS certificate paths used by the invoke command:

```bash
export ORDERER_CA=${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem

export ORG1_TLS=${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt

export ORG2_TLS=${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
```

Create a short shell function to avoid repeating the long invoke command:

```bash
invokeLoan() {
  peer chaincode invoke \
    -o localhost:7050 \
    --ordererTLSHostnameOverride orderer.example.com \
    --tls --cafile "$ORDERER_CA" \
    -C mychannel -n loancc \
    --peerAddresses localhost:7051 \
    --tlsRootCertFiles "$ORG1_TLS" \
    --peerAddresses localhost:9051 \
    --tlsRootCertFiles "$ORG2_TLS" \
    -c "$1"
}
```

The sample test network's default endorsement policy requires endorsements from Org1 and Org2, so both peer addresses are included.

---

## 9. Execute and Test the Chaincode

### Test 1: Create loan applications

Create the first application:

```bash
invokeLoan '{"function":"CreateLoanApplication","Args":["APP001","USER001","50000"]}'
```

Create the second application:

```bash
invokeLoan '{"function":"CreateLoanApplication","Args":["APP002","USER002","75000"]}'
```

Both applications should be created with status `Pending`.

### Test 2: Try approving as an unauthorised identity

The CLI is currently using the Org1 administrator identity. Try to approve the first application:

```bash
invokeLoan '{"function":"ApproveLoan","Args":["APP001"]}'
```

Expected result: the transaction is rejected with an error similar to:

```text
Only bank officers can approve or reject loans
```

This verifies the role check.

### Test 3: Switch to the bank officer identity

```bash
export CORE_PEER_MSPCONFIGPATH=${PWD}/organizations/peerOrganizations/org1.example.com/users/officer1@org1.example.com/msp
```

### Test 4: Approve the first application

```bash
invokeLoan '{"function":"ApproveLoan","Args":["APP001"]}'
```

Expected status: `Approved`.

### Test 5: Reject the second application

```bash
invokeLoan '{"function":"RejectLoan","Args":["APP002"]}'
```

Expected status: `Rejected`.

### Test 6: Retrieve an application

```bash
peer chaincode query -C mychannel -n loancc \
  -c '{"function":"GetLoanApplication","Args":["APP001"]}'
```

The result should show `APP001` with status `Approved`, including its decision history.

### Test 7: Retrieve decision history

```bash
peer chaincode query -C mychannel -n loancc \
  -c '{"function":"GetDecisionHistory","Args":["APP001"]}'
```

The result should contain the `Submitted` and `Approved` history entries. Transaction IDs and identity strings are generated by Fabric and will differ for each run.

---

## 10. Expected Results

| Application ID | Applicant ID | Requested Amount | Final Status |
|---|---|---:|---|
| APP001 | USER001 | 50000 | Approved |
| APP002 | USER002 | 75000 | Rejected |

The application history records the initial submission and the bank officer's decision, along with the transaction ID and submitting identity.

## 11. Important Validation Checks

The chaincode performs these checks:

1. It rejects an application if its Application ID already exists.
2. It rejects a zero, negative, or invalid loan amount.
3. It allows approval and rejection only when the caller has `role=bankOfficer`.
4. It allows a decision only when the current status is `Pending`.
5. It returns an error if the requested Application ID does not exist.
6. It stores each successful decision in `decisionHistory`.

## 12. Common Commands

Stop the network and remove generated network containers and artifacts:

```bash
./network.sh down
```

Check running Docker containers:

```bash
docker ps
```

Check the network script options:

```bash
./network.sh -h
```

If the network has been stopped, start it again using the network setup and deployment steps above. The officer registration step only needs to be repeated if its CA identity data has been removed.

## 13. Viva Questions

**1. What is chaincode?**  
Chaincode is a smart contract in Hyperledger Fabric. It contains the business rules used to read and update ledger data.

**2. What is Fabric CA?**  
Fabric CA is a Certificate Authority used to register identities and issue their digital certificates.

**3. What is ABAC?**  
Attribute-Based Access Control checks a user's certificate attributes before allowing an operation. This practical checks `role=bankOfficer`.

**4. What does `getState()` do?**  
It reads a value from the ledger using its key.

**5. What does `putState()` do?**  
It writes a new value or an updated value to the ledger.

**6. What is the Application ID used for?**  
It is the unique key used to identify and retrieve a loan application.

**7. Why does an application start with `Pending`?**  
Because it has not yet been approved or rejected by a bank officer.

**8. What happens if an already approved application is approved again?**  
The chaincode rejects the operation because its status is no longer `Pending`.

**9. What is the purpose of `decisionHistory`?**  
It records the submission and later decisions, including the identity and transaction ID.

**10. What is the difference between invoke and query?**  
Invoke submits a transaction that can change ledger state. Query reads ledger data without changing it.

---

## 14. Official References

- [Using the Fabric test network](https://hyperledger-fabric.readthedocs.io/en/latest/test_network.html)
- [Deploying a smart contract to a channel](https://hyperledger-fabric.readthedocs.io/en/latest/deploy_chaincode.html)
- [Fabric CA User's Guide](https://hyperledger-fabric-ca.readthedocs.io/en/latest/users-guide.html)
- [Fabric CA and identity registration examples](https://github.com/hyperledger/fabric-samples)

> **Note:** These instructions use the Hyperledger Fabric `fabric-samples/test-network` setup and JavaScript chaincode. The exact commands and dependency versions should match the Fabric version installed in your practical laboratory.
