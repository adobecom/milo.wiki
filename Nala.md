
## NALA Introduction: 

Automated E2E UI testing of Milo-based projects.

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


## Nala test creation:

NALA Test creation is Quick and Easy:

* **Test Scripts:** For the first time, create the following files, and then update or add specs and tests/test steps
   * `.page.js` for page selectors/ locator
   * `.spec.js` for adding test cases/specs
   * `.test.js` for validating test case/specs

* **Code Snippets:** Use below code snippets commands to create required page objects, specs and tests
   * `create nala page`
   * `create nala spec`
   * `add nala spec`
   * `create nala test`
   * `add nala test`

* **Test Pages:** For the first time, create the following files, and then update or add specs and tests/test steps
   * Test pages needs to created under `draft>>nala` folder in share point.

## Nala test run:

NALA tests can be run in the following modes on multiple browsers (Chrome, Firefox, Web Kit, etc.), platforms (Linux, Windows, macOS, etc.), and application environments ( local, libs, stage, main, feature-branch, etc.).

* **Headless mode**
* **UI Mode**
* **Debug mode**

* **Running Tests**
   * Run/debug tests on localhost `(https://localhost:3000/)`
   * Run/debug tests on libs `(https://localhost:6456)`
   * Run/debug tests on feature branch `( https://feature-branch--milo--adobecom/)`
   * Run/debug test with `?milolibs=<>`
   * Run tests on the PR branch `( GitHub Actions)`
   * Run tests on stage, main branches `( GitHub Actions)`  
   * Run test on milolibs `( GitHub Actions)`
   * Run test on Circle Ci `( inside adobe n/w)`

## Nala Run command:

* **`npm run nala <env> [options]`**
   * Env: `[local | libs | stage | etc. ] default: local`
   * Options: 
      * `browser=<chrome|firefox|webkit>`           _Browser to use (default: chrome)_
      * `device=<desktop|mobile>`                   _Device (default: desktop)_
      * `test=<.test.js>`                           _Specific test file to run (runs all tests in the file)_
      * -g, --g=<@tag>                              _Tag to filter tests by annotations ex: @test1 @accordion @marquee_
      * mode=<headless|ui|debug|headed>             _Mode (default: headless) _
      * config=<config-file>                        _Configuration file (default: Playwright default)_
      * project=<project-name>                      _Project configuration (default: milo-live-chromium)
      * milolibs=<local|prod|feature|any|>          _Milolibs?=<env> 

.