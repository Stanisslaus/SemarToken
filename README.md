# 💠 Semar Token (SMR)

**Semar Token (SMR)** adalah token ERC-20 berbasis **Polygon Amoy Testnet** yang dikembangkan menggunakan **Remix IDE** dan **OpenZeppelin Contracts**.  
Token ini dibuat sebagai proyek edukasi dan eksplorasi pengembangan aset digital di jaringan Polygon.

---

## 🔹 Informasi Token

| Detail | Nilai |
|--------|-------|
| **Nama Token** | Semar Token |
| **Simbol** | SMR |
| **Desimal** | 18 |
| **Total Supply (initial)** | Ditentukan saat deploy |
| **Jaringan** | Polygon Amoy Testnet |
| **Standar** | ERC-20 (OpenZeppelin) |

---

## 🔧 Smart Contract

Kontrak dibuat menggunakan Solidity versi **^0.8.20**, dengan template dari **OpenZeppelin ERC20 dan Ownable**.  
Berikut cuplikan utama kontraknya:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/ERC20.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/access/Ownable.sol";

contract SemarToken is ERC20, Ownable {
    uint8 private constant DECIMALS = 18;

    constructor(uint256 initialSupply) ERC20("Semar Token", "SMR") {
        _mint(msg.sender, initialSupply * (10 ** uint256(DECIMALS)));
    }

    function mint(address to, uint256 amount) external onlyOwner {
        _mint(to, amount);
    }

    function decimals() public pure override returns (uint8) {
        return DECIMALS;
    }
}
