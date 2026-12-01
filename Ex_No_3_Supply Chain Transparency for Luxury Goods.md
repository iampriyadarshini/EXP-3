# NAME : PRIYADARSHINI K
# REG NO : 212224100046
# DATE : 01.12.2026
# Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
# Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.


# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
# Expected Output:
A luxury good (e.g., a Rolex watch) is registered on-chain.

<img width="1600" height="898" alt="WhatsApp Image 2026-11-30 at 11 20 08 PM" src="https://github.com/user-attachments/assets/bea20909-9f0c-4e83-849c-1a8cd4b341c9" />



Ownership is transferred at every checkpoint.

<img width="1600" height="895" alt="WhatsApp Image 2026-11-30 at 11 20 09 PM" src="https://github.com/user-attachments/assets/1aa2e8d1-76bb-4c5e-9f15-ab566c850ffe" />



Buyers can check the authenticity before purchasing.

<img width="1600" height="895" alt="WhatsApp Image 2026-11-30 at 11 20 09 PM" src="https://github.com/user-attachments/assets/ed0be650-7cbf-4a6d-a31d-5f8c55f0a1e2" />



# High-Level Overview:

Helps prevent counterfeit luxury goods.

Teaches real-world supply chain use cases.

# RESULT : 
Thus, the smart contract that tracks the supply chain of luxury goods is successfully implemented and the output is verified.
