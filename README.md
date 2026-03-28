# Beacon-Proxy-Upgradeable-via-Beacon-// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/proxy/beacon/UpgradeableBeacon.sol";
import "@openzeppelin/contracts/proxy/beacon/BeaconProxy.sol";

// Beacon contract
contract LogicBeacon is UpgradeableBeacon {
    constructor(address initialImplementation) UpgradeableBeacon(initialImplementation) {}
}

// Implementation (LogicV1 similar to Transparent example)
contract LogicV1Beacon {
    uint256 public data;
    function setData(uint256 _data) public { data = _data; }
}
