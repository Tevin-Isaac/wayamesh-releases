# Wayamesh security

**Status, 30 December 2026: testnet only. Not ready for real money.** This page says what is protected, what is not, and what must happen before a mainnet launch.

The contract and both wallets have had internal reviews, including AI-assisted ones. That is **not** an independent audit.

| | |
|---|---|
| Contract | `MeshPayV5` on Arc Testnet: [`0xf381ae00699990d51197F00Ae33AB6454858D5B5`](https://explorer.testnet.arc.io/address/0xf381ae00699990d51197F00Ae33AB6454858D5B5), source verified |
| Android app | 1.9.0 beta 1 |
| Web wallet | https://wayamesh.xyz/app |

## Update now

Android versions before 1.9.0 sign payments for an older contract, and the current web wallet does not accept new payments from them. Install 1.9.0 over your current app; your wallet stays. Payments you already hold can still be settled, and the app offers to move your reserve. Money you set aside for someone on the previous contract stays there until its date.

## Security changes in this release

**Contract**
- **No tips.** The sender pays exactly the amount. The recipient pays one 0.5% fee, and a third phone that delivers the payment earns half of that fee, even with no USDC of its own. A tip field in a payment is refused.
- **Guarantees.** You can set money aside for one shop or person until a date. Until then only they can be paid from it, and you cannot withdraw it, spend it elsewhere or take it back.
- A signed payment that its payer cannot cover can be recorded on the contract, which blocks that much from being withdrawn until it settles.
- Contract wallets can no longer be payers, because changing their owner could cancel payments already handed over.
- Setting an offline budget clears any earlier withdrawal request, and unused requests lapse.

**Android**
- Fingerprint or face unlock, including phones whose face unlock Android does not rate as strong.
- Links from other apps can only open Wayamesh or fill in the Send screen for you to review.
- The recovery phrase and signing out both ask for your fingerprint, face or phone PIN, if the phone has one set up. Screenshots are blocked on all recovery screens.
- A received payment is shown as "not paid yet" until it settles, unless it is guaranteed.
- Microphone, storage and draw-over-other-apps permissions removed.
- Bluetooth payments from strangers are limited, so they cannot crowd out real ones.

**Web**
- Every payment asks for your face, fingerprint, PIN or passphrase. A group payout asks once, and a scheduled payment asks when you set it up.
- The saved wallet is encrypted with your PIN and a second key that the browser will not export. Copied wallet data did not open in another browser in our test, even with the correct PIN.
- Money promised to unsettled payments is checked on the contract again before every withdrawal.

**Both**
- Money set aside for you is listed on your home screen, online and offline. The block explorer only tells the app whom to check; amounts and dates are read from the contract.
- New contacts whose names look like someone you already saved are shown with part of their address.

## How payments are protected

- A payment is signed on your device. The signature covers the amount, recipient and contract, so nobody can change them, and the contract pays each payment once.
- Signed payments do not expire, and nobody can cancel them.
- The contract has no owner, admin key, pause or upgrade path. Circle can block an address or pause USDC itself.
- Your keys and recovery phrase never leave your device. Wayamesh never asks for them.

## What is still true

- **A payment without a guarantee is a promise until it settles.** A dishonest payer using modified software can pay their own second address first, or sign the same money to two people. No blockchain can prevent this while everyone is offline. Settle before handing over anything you cannot afford to lose, or ask for a guarantee.
- **A guarantee has an end date.** Settle before it. It also assumes that you receive payments on one phone.
- **A web PIN is weaker than a passphrase** against someone who copies your whole browser profile or runs code in your browser.
- **Ordinary face unlock is checked by the app, not by the phone's security chip.** A fingerprint is stronger.
- **Adding a fingerprint or face to your phone can lock the wallet key.** Your recovery phrase is then the way back in.
- **Unsettled payments exist only on your device.** Losing it before they settle can lose them.
- **Chat relays can see your network address** and the key you receive on, but not your messages.
- **Bluetooth, face and fingerprint unlock have not been tested on a range of real phones.**
- **M-Pesa is a sandbox demo.**
- **The web wallet runs code from its host.** A compromised host could serve a malicious version.

## What was tested

- 139 contract tests. Seven are randomised with 128,000 actions each, including a payer who keeps trying to take guaranteed money back.
- On Arc Testnet, a payer emptied their open balance to a second address and the guaranteed recipient was still paid (previous contract version, same guarantee code).
- On Arc Testnet, a courier with an empty wallet delivered a payment through the live service and was paid.
- 27 web wallet test suites and 161 mobile tests.

## Before mainnet

1. An independent audit of the contract and both wallets.
2. A public bug bounty and a private way to report problems.
3. A new deployment with a 7-day withdrawal delay.
4. Testing on a range of real phones.
5. The web wallet on its own subdomain, with a published hash of each build.
6. A review and update of third-party packages.
7. Small deposit limits at launch.
8. Legal review in each country served.

## Reporting a problem

Use the contact on [wayamesh.xyz](https://wayamesh.xyz) and include steps to reproduce if you can. Please give us a chance to fix it before you publish it.
