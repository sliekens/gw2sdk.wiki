Some datasets are stored along with source code, it helps to speed up the integration tests. Mainly data that doesn't change very often, or is too slow to pull from the web each time.

There is a console app named TestDataHelper for the purpose of making an offline copy of these datasets. There is also a PowerShell script (Invoke-TestDataHelper.ps1) that puts all the files in the right place for the test suite.

Last but not least, you need Git LFS (Large File Storage) installed to push and pull the test data.

Ubuntu:

``` sh
sudo apt-get install git-lfs
```

Then run these commands to pull the files from GitHub. You should only have to do this once, after that you can just use Git commands as normal.

``` sh
cd GW2SDK # path where you cloned GW2SDK
git lfs install
git lfs pull
```