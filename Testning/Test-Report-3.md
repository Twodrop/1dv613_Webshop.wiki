

## Results

### Manual tests 
**Date:**  25/5-2026
**Version:** -  
**Test environment:** *MacOS, Chrome*

| Test | Result | Comment |
|---|---|---|
| TC1.1 | ✅ Pass | |
| TC1.2 | ✅ Pass | |
| TC1.3 | ✅ Pass | |
| TC1.4 | ✅ Pass | |
| TC1.5 | ✅ Pass | |
| TC2.1 | ✅ Pass | |
| TC2.2 | ✅ Pass | |
| TC2.3 | ✅ Pass | |
| TC2.4 | ✅ Pass | |
| TC2.5 | ✅ Pass | |
| TC3.1 | ✅ Pass | |
| TC4.1 | ✅ Pass | |
| TC6.1 | ✅ Pass | |

### Automated tests (Playwright) 
**Date:**  25/5-2026
**Version:** -  
**Test environment:** On production server, Playwright using Webkit, Chromium and Firefox

![Playwright_Test_Report](uploads/67c00946bacf2ead420dfae4dd185280/Screenshot_2026-05-31_at_20-14-58_Playwright_Test_Report.png){width=412 height=600}

## Findings & improvements

### Bugs
| Description | Test | Issue |
| ------ | ------ | ------ |
|Admin playwright tests is missing authentication for admin page|admin.spec.js| |
|Add to cart button on individual product page is not working|TC3.1 (not part of test, but found during)|        |
|Remember me for 30 days button is there, but functionality is not implemented| none        |     |
|Links in footer just links to homepage |  none |     |
|Alerts are not appropriately colored |  none |     |