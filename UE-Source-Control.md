# Unreal Engine Source Control

We'll be using Unreal Engine's Source Control to handle checking out different files we're working on. This should limit people working on the same files to avoid any merge conflicts!

## PLEASE READ THIS FIRST: Setup


***
### Pre-requisites

- Each member working in the project will need to set this up on their local machine
- Ensure that Git is installed on your system. If not, download and install it from [Git's official website](https://git-scm.com/).
- Ensure you have access to the WinterJam repository
***

In the Unreal Editor, click on Source Control on the bottom-right of the editor and click on Connect to Source Control

![Screenshot 2023-11-22 043032](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/9d22bfb0-cf52-4563-85c6-9ad8f1f999f1)

In the prompt, select **Git (beta version)** as the **Provider**, confirm the Git Path points to the correct path, confirm the rest of the information is correct (specific to you). Finally, click on Accept Settings

![Screenshot 2023-11-22 043453](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/3cc6ffe2-d09d-4d38-920c-0b1c852f1c3a)

You can adjust any Source Control settings in your **Editor Preferences > Loading & Savings** section

![Screenshot 2023-11-22 043736](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/cadb6977-2e1c-4005-9ae3-397cf412bedc)

## Adding a new file

If you added a new file, you'll see a red plus in the top-right corner of the asset that will be added

![Screenshot 2023-11-22 032847](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/dc13d65f-7070-4c3d-9d04-6134590b2aec)

You have the option to commit the file from the Unreal Editor at the bottom-right corner of the editor

![Screenshot 2023-11-22 032927](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/30ee54d4-8de2-4c8e-8347-75a7d9bcadc1)

You'll be prompted to add a description/commit message

![Screenshot 2023-11-22 032949](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/5b7ed997-e0b0-4451-9cf3-192dc58974bd)

Once you click Submit, you'll see a message that it was committed to your branch

![Screenshot 2023-11-22 032957](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/38bdafba-1951-492a-97a5-c2986825a2cd)

You can confirm this by looking in the history in the GitHub Desktop UI > History

![Screenshot 2023-11-22 033040](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/6237e883-c680-4230-899e-928c9a277bb1)

```
NOTE: You don't have to commit anything in the Unreal Editor if you prefer using the GitHub Desktop UI since this will still show up as a new file
```

## File checked out by you

You'll see a red checkmark in the top-right corner of the file if you've made any modifications to the file

![Screenshot 2023-11-22 033142](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/0376a7d5-eb6b-4070-9495-2a29ac285942)

You can either commit this change in the Unreal Editor or use the GitHub Desktop UI. Below is an example of the change in the GitHub Desktop UI

![Screenshot 2023-11-22 033236](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/450e6617-6065-4730-9400-74aeaf84bf64)

## Checking the diff

You can check to see what you've changed in the file by right-clicking on an asset and clicking on Diff against depot

![Screenshot 2023-11-22 035014](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/430251b7-871b-4d4a-aba3-cca9d85c8e58)

The areas changed are in yellow text on the left. Selecting this will display the diff

![Screenshot 2023-11-22 035037](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/dddc3a75-1912-427c-b834-87364892a33f)

## Revert changes

You can also revert changes by right-clicking on the asset and selecting Source Control > Revert

![Screenshot 2023-11-22 035612](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/a622011b-6c04-4249-9155-a35eb7ff3c1e)

This will open a prompt to select any files you want to revert

![Screenshot 2023-11-22 035624](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/49a7ed54-aeef-4d12-886e-1ab00aa32292)

The asset should update by removing any status icons from the top-right corner

![Screenshot 2023-11-22 035637](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/72461fc9-b93c-4246-94ee-8b36c671e2db)

## Status Icons
![Screenshot 2023-11-22 032751](https://github.com/Distance-Over-Time/WinterJam/assets/20312973/c2f5e531-ada4-4f3c-bf00-bb356891ba49)

### More info [**here**](https://docs.unrealengine.com/5.1/en-US/source-control-in-unreal-engine/)