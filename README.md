This is the README.md structure for recording Contract information, Wallet Addresses, and Transaction Flow structure on the Bitcoin network, as per the details you provided.
README.md - Bitcoin Contract & Wallet Structure

Bitcoin Blockchain Contract & Account Registry (Commis)

This document describes the account structure, wallet, and transaction flow on the Bitcoin Mainnet network for reference and verification.

1. Overview of Primary Accounts


Role	Account Name	Address type	Wallet number (Bitcoin Address)
Main Contract / Account
	Etpc4two	Native SegWit (Bech32)	bc1qq8dxdalmj3f89v5xm5f3y70sec9s0fa7qpesl7
API Key Reference Account
	Apikey Account	Legacy (P2PKH)	1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa


2. Wallet Routing and Management Structure (Routing & Hardware Wallets)


🔹 Change Address (#fromchange)

• Account Name: Etpc5two
• Role: Change Output / Transaction Routing (tx)
• Address: bc1qa3vhgmfe4waf96r8yucuaq6kxc9g4aulx3kp7d

🔹 Hardware Wallet (#OnekeyWallet)

• Account Name: Etpc6two
• Wallet Type: OneKey Hardware Wallet (tc address)
• Address: bc1qc9jrpufhwhuvs5m6hp9yttw53tfugnlm9ny5r6

3. Transaction Flow Diagram

Show Code
Download diagram SVG

[Apikey Account: 1A1zP1...ivfNa]  (Reference / Genesis Anchor)
               │
               ▼
[Primary Account: Etpc4two] ──► bc1qq8dxdalmj3f89v5xm5f3y70sec9s0fa7qpesl7
               │
               ├──► (Change / Routing: #fromchange)
               │     └──► [Etpc5two]: bc1qa3vhgmfe4waf96r8yucuaq6kxc9g4aulx3kp7d
               │
               └──► (Cold Storage / Signing: #OnekeyWallet)
                     └──► [Etpc6two]: bc1qc9jrpufhwhuvs5m6hp9yttw53tfugnlm9ny5r6

Contract and Security Notes

1. Network Verification: All transactions are conducted on the Bitcoin (BTC) network. Please verify the prefix ( and ) before making any transfer.bc1q...1...
2. Genesis Address Notice: This address is a Public Genesis Block Address and is for reference only (read-only/reference). Balances cannot be sent from this address.1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
3. Private Key & API Security: Never store your Private Key, Seed Phrase, or Secret API Key in a file or public repository.README.md
If you require further customization of the document, please provide the following details so I can revise it to best suit your specific needs:
• The purpose of a contract (e.g., commission-sharing system, escrow system, or automated accounting system).
• Terms and conditions for transfer or percentage (%) between accounts , andEtpc4twoEtpc5twoEtpc6two
• Language of the documentation (needs to be entirely in English for GitHub upload or in Thai).

# Bitcoin Blockchain Contract & Account Registry

This document defines the official account registry, wallet addresses, and transaction routing references for the **Bitcoin Blockchain Contract**.

---

## 📋 Account & Address Summary

| Account Name | Tag / Role | Address Type | Bitcoin Address |
| :--- | :--- | :--- | :--- |
| **Etpc4two** | Primary Contract Account | Native SegWit (Bech32) | `bc1qq8dxdalmj3f89v5xm5f3y70sec9s0fa7qpesl7` |
| **Apikey Account** | API Reference / Anchor | Legacy (P2PKH) | `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa` |
| **Etpc5two** | `#fromchange` (`tx`) | Native SegWit (Bech32) | `bc1qa3vhgmfe4waf96r8yucuaq6kxc9g4aulx3kp7d` |
| **Etpc6two** | `#OnekeyWallet` (`tx address`) | Native SegWit (Bech32) | `bc1qc9jrpufhwhuvs5m6hp9yttw53tfugnlm9ny5r6` |

---

## 🔐 Detailed Contract Account Structure

### 1. Primary Account
* **Account Name:** `Etpc4two`
* **Address:** `bc1qq8dxdalmj3f89v5xm5f3y70sec9s0fa7qpesl7`
* **Role:** Core operational address bound to the Bitcoin contract.

### 2. API Key Reference Account
* **Account Name:** `Apikey Account`
* **Address:** `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`
* **Role:** Reference anchor for API queries and ledger verification *(Bitcoin Genesis Block address)*.

### 3. Change Output Account (`#fromchange`)
* **Account Name:** `Etpc5two`
* **Tag:** `#fromchange`
* **TX Address:** `bc1qa3vhgmfe4waf96r8yucuaq6kxc9g4aulx3kp7d`
* **Role:** Designated change output address (`tx`) for unspent transaction outputs (UTXO).

### 4. Hardware Wallet Account (`#OnekeyWallet`)
* **Account Name:** `Etpc6two`
* **Tag:** `#OnekeyWallet`
* **TX Address:** `bc1qc9jrpufhwhuvs5m6hp9yttw53tfugnlm9ny5r6`
* **Role:** OneKey cold storage transaction address (`tx address`) for secure settlement and verification.

---


## 📄 Machine-Readable Contract Payload (JSON)

```json
{
  "network": "Bitcoin",
  "contract_registry": [
    {
      "account_name": "Etpc4two",
      "role": "primary",
      "address": "bc1qq8dxdalmj3f89v5xm5f3y70sec9s0fa7qpesl7"
    },
    {
      "account_name": "Apikey Account",
      "role": "apikey_reference",
      "address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa"
    },
    {
      "account_name": "Etpc5two",
      "tag": "#fromchange",
      "role": "change_tx",
      "tx": "bc1qa3vhgmfe4waf96r8yucuaq6kxc9g4aulx3kp7d"
    },
    {
      "account_name": "Etpc6two",
      "tag": "#OnekeyWallet",
      "role": "hardware_tx",
      "tx_address": "bc1qc9jrpufhwhuvs5m6hp9yttw53tfugnlm9ny5r6"
    }
  ]
}

#Security export

• Only public wallet addresses are documented in this README.md. Never expose private keys, recovery seed phrases, or secret API credentials.
• Verify all Bech32 (bc1q...) and Legacy (1A1z...) address strings prior to signing or broadcasting transactions.

If you would like to customize this further, let me know:
• Specific contract conditions (such as UTXO rules, multisig requirements, or OP_RETURN data) to include in the documentation
• Direct file export if you want me to generate this as a downloadable README.md file
I can adjust the layout or export it ready for your repository.

#Structure

ETPC-BITCOIN-CONTRACT/
│
├── README.md
├── requirements.txt
├── .env
├── .gitignore
│
├── config/
│   └── accounts.py
│
├── contracts/
│   └── contract.json
│
├── blockchain/
│   ├── api.py
│   ├── balance.py
│   ├── utxo.py
│   └── transaction.py
│
├── security/
│   └── validation.py
│
└── main.py

#requirements.txt

requests>=2.32.0
python-dotenv>=1.0.0
bitcoinlib>=0.7.0

#config/accounts.py

ACCOUNTS = {
    "Etpc4two": {
        "role": "Primary Contract Account",
        "type": "Native SegWit",
        "address": "bc1qq8dxdalmj3f89v5xm5f3y70sec9s0fa7qpesl7"
    },

    "Apikey Account": {
        "role": "API Reference / Anchor",
        "type": "Legacy",
        "address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa"
    },

    "Etpc5two": {
        "role": "fromchange",
        "type": "Native SegWit",
        "address": "bc1qa3vhgmfe4waf96r8yucuaq6kxc9g4aulx3kp7d"
    },

    "Etpc6two": {
        "role": "OnekeyWallet",
        "type": "Native SegWit",
        "address": "bc1qc9jrpufhwhuvs5m6hp9yttw53tfugnlm9ny5r6"
    }
}

#contracts/contract.json

{
  "contract_id": "ETPC-BTC-001",
  "project": "ETPC Bitcoin Contract System",
  "network": "mainnet",
  "blockchain": "Bitcoin",
  "symbol": "BTC",
  "decimals": 8,
  "smallest_unit": "satoshi",
  "transaction_model": "UTXO",
  "accounts": {
    "primary": "Etpc4two",
    "api_reference": "Apikey Account",
    "change": "Etpc5two",
    "destination": "Etpc6two"
  },
  "security": {
    "private_key_storage": false,
    "automatic_broadcast": false,
    "verify_transaction": true
  }
}

#blockchain/api.py

import requests

API_BASE = "https://blockstream.info/api"

def api_get(endpoint):

    url = f"{API_BASE}/{endpoint}"

    response = requests.get(
        url,
        timeout=30
    )

    response.raise_for_status()

    return response.json()

#blockchain/balance.py

from blockchain.api import api_get

def get_balance(address):

    data = api_get(f"address/{address}")

    confirmed = (
        data["chain_stats"]["funded_txo_sum"]
        - data["chain_stats"]["spent_txo_sum"]
    )

    unconfirmed = (
        data["mempool_stats"]["funded_txo_sum"]
        - data["mempool_stats"]["spent_txo_sum"]
    )

    return {
        "confirmed_satoshi": confirmed,
        "unconfirmed_satoshi": unconfirmed,
        "confirmed_btc": confirmed / 100_000_000,
        "unconfirmed_btc": unconfirmed / 100_000_000
    }

#blockchain/utxo.py

from blockchain.api import api_get

def get_utxo(address):

    data = api_get(f"address/{address}/utxo")

    results = []

    for item in data:

        results.append({
            "txid": item["txid"],
            "vout": item["vout"],
            "value_satoshi": item["value"],
            "confirmed": item["status"]["confirmed"]
        })

    return results

#blockchain/transaction.py

from blockchain.api import api_get

def get_transaction(txid):

    data = api_get(f"tx/{txid}")

    return {
        "txid": data["txid"],
        "version": data["version"],
        "locktime": data["locktime"],
        "size": data["size"],
        "weight": data["weight"],
        "fee": data.get("fee"),
        "status": data["status"]
    }

#security/validation.py

import re

def validate_address(address):

    if address.startswith("bc1"):
        return bool(
            re.fullmatch(r"bc1[a-z0-9]{20,}", address)
        )

    if address.startswith(("1", "3")):
        return bool(
            re.fullmatch(r"[13][a-km-zA-HJ-NP-Z1-9]{25,34}", address)
        )

    return False

#main.py

import json

from config.accounts import ACCOUNTS
from blockchain.balance import get_balance
from blockchain.utxo import get_utxo
from security.validation import validate_address


def main():

    report = {}

    for name, account in ACCOUNTS.items():

        address = account["address"]

        print(f"\nChecking: {name}")

        if not validate_address(address):

            report[name] = {
                "error": "Invalid address format"
            }

            continue

        try:

            balance = get_balance(address)
            utxos = get_utxo(address)

            report[name] = {
                "role": account["role"],
                "address": address,
                "address_type": account["type"],
                "balance": balance,
                "utxo_count": len(utxos),
                "utxo": utxos
            }

            print("BTC:", balance["confirmed_btc"])
            print("UTXO:", len(utxos))

        except Exception as error:

            report[name] = {
                "error": str(error)
            }

    with open(
        "report.json",
        "w",
        encoding="utf-8"
    ) as file:

        json.dump(
            report,
            file,
            indent=4,
            ensure_ascii=False
        )

    print("\nCompleted.")
    print("Report saved: report.json")


if __name__ == "__main__":
    main()

#.env

BLOCKCHAIN_NETWORK=mainnet
BLOCKCHAIN_API=https://blockstream.info/api

# Optional: API credentials for a provider that requires them
BLOCKCHAIN_API_KEY=

#gitignore

.env
__pycache__/
*.pyc
venv/
.venv/
report.json
*.pem
*.key

# Install libraries
pip install -r requirements.txt

# Run project
python main.py

report.json

{
    "Etpc4two": {
        "role": "Primary Contract Account",
        "address": "bc1qq8dxdalmj3f89v5xm5f3y70sec9s0fa7qpesl7",
        "address_type": "Native SegWit",
        "balance": {
            "confirmed_satoshi": 0,
            "unconfirmed_satoshi": 0,
            "confirmed_btc": 0,
            "unconfirmed_btc": 0
        },
        "utxo_count": 0,
        "utxo": []
    }
}

