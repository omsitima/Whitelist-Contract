# Whitelist-Contract
Whitelist Contract
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Whitelist {
    mapping(address => bool) public whitelisted;

    function add(address user) public {
        whitelisted[user] = true;
    }
}
