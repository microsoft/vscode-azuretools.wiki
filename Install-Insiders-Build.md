If you would like to install an insiders version of an Azure extension for VS Code follow these steps:

1. To get the latest build from master, click the "Azure Pipelines" badge in the extension's README:

    ![52432614-b973b980-2abf-11e9-9d78-9f879bbcb631](https://user-images.githubusercontent.com/11282622/75065773-55d7e680-549e-11ea-85be-d6b72608f203.png)

1. Once you've navigated to the desired build in Azure Dev Ops, select "1 published" under "Artifacts":

    ![Screen Shot 2020-02-21 at 11 29 37 AM](https://user-images.githubusercontent.com/11282622/75065392-a26ef200-549d-11ea-83e1-45d3c831589d.png)

1. Download the artifact:

    ![Screen Shot 2020-02-21 at 11 32 08 AM](https://user-images.githubusercontent.com/11282622/75065515-dc3ff880-549d-11ea-8faf-2ec125ba2f2c.png)

1. Extract the the downloaded zip and you should see a file similar to `vscode-azurefunctions-*.vsix`
1. In VS Code, navigate to the "Extensions" view and select "Install from VSIX..." from the menu on the upper right

    ![52432759-29823f80-2ac0-11e9-9249-f21814d506ab](https://user-images.githubusercontent.com/11282622/75065774-57091380-549e-11ea-9986-021f9251d69b.png)

1. Select the file you just downloaded