ACE FINANCIAL — COMPLETE CURRENT PORTAL PACKAGE

PACKAGE CONTENTS
- index.html  : Customer portal
- agent.html  : Agent portal
- admin.html  : Admin portal (deploy separately at its own URL if desired)
- images/     : Required website images and logos
- fonts/      : Required local fonts
- INTEGRATION-STATUS.txt : Shared database feature scope and operational limits
- INTEGRATION-REVIEW.txt : Earlier integration review notes

DEPLOYMENT
1. Extract this ZIP.
2. Deploy index.html, agent.html, images/, and fonts/ to the Customer/Agent hosting location, preserving folder structure.
3. Deploy admin.html to the separate Admin hosting location/URL.
4. Keep the same JsonBin Bin ID and Access Key configuration in all three portals.
5. Test with demo accounts and sample values only.

IMPORTANT
This is an internal shared-database demo/workflow integration. Approving a bill payment, wire, deposit, or crypto request updates the internal demo ledger; it does not transmit money through a bank, biller, payment processor, ATM, or cryptocurrency exchange. Scheduled bill records are saved but do not automatically execute. Browser-delivered database credentials are not safe for production. Use a secured server-side API and rotate exposed credentials before handling real customer data or funds.
