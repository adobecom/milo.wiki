
## NALA: Automated E2E UI testing of Milo-based projects.

* End-to-End UI Automation Framework for Milo and Milo-based Projects
* Built around the Microsoft Playwright tool
* Easy to create UI automation test scripts by anyone
* Provides flexibility to run and debug tests in the developer environments (local, libs,  and feature branches).
* Offers the capability to run tests on various platforms and browser combinations (Windows, Linux, MacOS, & Chrome, Firefox, Web Kit, etc.).
* Supports running UI tests on PR branches via GitHub Actions, Circle Ci, and Jenkins for PR approvals


## Nala Directory Structure:

NALA folder contains all UI tests
* **Block folder:** Contains tests for all Milo blocks.
* **Feature folder:** Contains tests for all Milo features.
* **Libs folder:** Contains web and other test/validation libraries
* **Util folder:** Contain utility methods like a reporter, slack integrations, etc.

   ![image](https://github.com/user-attachments/assets/280792ed-6251-434d-b53f-688ff4558ddc)

## Nala Test Structure:

NALA test contains 3 main files
* **.page.js:**
   * Contains page object class  block and features
   * Contains locators for all web elements

* **.spec.js:**
   * Contains test cases or spec
   * Includes test pages and test data

* **.test.js:**
   * Validates the test cases/specs
   * Runs on different platforms or browsers ( UI, Debug and Headless mode)

![image](https://github.com/user-attachments/assets/03a0d1a9-5b6f-4539-b6df-563e480c7988)

## Nala Tests:

* **.page.js (page object):**

   
   ![image](https://github.com/user-attachments/assets/c1fd5355-5620-4a17-896b-c2379a6b7fe4)


* **.spec.js (test case/feature spec):**

   
   ![image](https://github.com/user-attachments/assets/fad499c8-2e9d-4bfd-bda4-0a2ea6cad654)

* **.test.js (test script):**

   
   ![image](https://github.com/user-attachments/assets/3aec8f04-6d1f-4924-a632-3dda22483192)




