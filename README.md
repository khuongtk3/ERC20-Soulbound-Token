# ERC20-Soulbound-Token
ERC20 Soulbound Token
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract Soulbound20 is ERC20 {
    constructor() ERC20("Soul20", "S20") {
        _mint(msg.sender, 1000 ether);
    }

    function _transfer(address, address, uint256) internal pure override {
        revert("Soulbound");
    }
}
