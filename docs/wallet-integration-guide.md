# Wallet Integration Guide

This guide explains how to integrate Coinbase Wallet SDK into your decentralized application (dApp) alongside other popular wallets like MetaMask and Trust Wallet.

## MetaMask Integration

To integrate MetaMask with Coinbase Wallet SDK, use the following steps:

1. **Detect MetaMask in the browser**:
   ```ts
   if (typeof window.ethereum !== "undefined") {
     console.log("MetaMask is installed");
   }
