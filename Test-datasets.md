# Test datasets

Some datasets are stored along with source code, it helps to speed up the integration tests. Mainly data that doesn't change very often, or is too slow to pull from the web each time.

There is a console app named TestDataHelper for the purpose of making an offline copy of these datasets. There is also a PowerShell script (Invoke-TestDataHelper.ps1) that puts all the files in the right place for the test suite.
