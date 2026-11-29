# Quality Control and Testing Policy

**Effective date:** November 28, 2026

This policy describes how **NamelessNanashi** checks items before shipping. The [Terms of Service](TERMS_OF_SERVICE.md), [Refund and Return Policy](REFUND_AND_RETURN_POLICY.md), and applicable legal rights govern warranties and remedies.

## 1. Hubs and Electronics

Before a hub ships, we:

- **Erase its flash memory** and install firmware whose download has been verified against its published checksum.
- **Test Wi-Fi:** confirm the hub's exact `OpenShock-` access point appears in a fresh scan.
- **Test RF:** send Beep, Vibrate, and Stop commands and confirm their IDs, channel, and modes using a separate RF receiver.
- **Factory-reset the hub after testing**, confirm the reset is acknowledged, and check that it responds after restarting. It arrives with saved settings cleared.

These checks use our open-source [OpenShock AutoFlasher](https://github.com/NanashiTheNameless/OpenShock-AutoFlasher). A hub that fails is repaired and retested; one that cannot pass does not ship.

## 2. Printed Parts

Printed cases and parts are inspected for defects and fit before assembly or packing.

## 3. Packing

Each order is checked against the ordered items and quantities before sealing and shipping.

## 4. QC Passed Sticker

Passing units receive a holographic **QC Passed** sticker. Contact us if your unit arrives without one.

## 5. Testing and Warranty

Testing checks operation at the time of testing. Warranty coverage, shipping damage, returns, and refunds follow the Refund and Return Policy and applicable law.

## 6. Problems After Delivery

Contact us with your order number, a description of the problem, and photos where helpful and safe to obtain. Stop using potentially unsafe hardware. The Refund and Return Policy explains reporting periods and next steps.

## 7. Changes

Updates identify their effective date; prior versions remain in repository history.
