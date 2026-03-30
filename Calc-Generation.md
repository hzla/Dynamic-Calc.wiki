# Guides to Generating Data Sources for Supported Roms

## Gen 3 Binary

### Prerequisites

Download and install [Hex Maniac Advance](https://github.com/haven1433/HexManiacAdvance)

### Step 1
Follow Further instructions here https://github.com/hzla/HMA-Calc-Export

## Gen 4 Binary

### Prerequisites 

Download and install the pokeweb prod-g4 branch from here: https://github.com/hzla/Pokeweb-Live/tree/prod-g4

Download and install Download and install [DSPRE](https://github.com/Mixone-FinallyHere/DS-Pokemon-Rom-Editor/releases)

This guide assumes your rom is named `my_rom.nds`

### Step 1

Drag your rom into the pokeweb root folder and navigate to the pokeweb folder using your terminal or powershell.

Run the following commands:

`python3 python/header_loader.py my_rom.nds password`
`python3 python/rom_loader.py my_rom.nds`

### Step 2

Copy paste the `pokeweb/texts` folder into pokeweb/projects/my_rom/texts
If you have changed ability names, pokemon names, move names, trainer names, trainer classes, or location names in your rom, replace the text files with your modified texts file. The text files can be obtained by copy pasting from DSPRE

Make sure your trainer class, trainer names, and locations text file are named `tr_classes.txt`, `tr_names.txt`, and `locations.txt`

### Step 3

in `pokeweb/routes.rb` line 29 and 30 you'll see 

```
		$rom_name = "projects/"
		session[:rom_name] = "projects/"
```

add the name of your rom like so

```
		$rom_name = "projects/my_rom"
		session[:rom_name] = "projects/my_rom"
```

Start pokeweb with `rackup config.ru` and visit `/publish_calc` in the url. You should now have a json file you can host on npoint.io

## Gen 5

Load your rom into Pokeweb

Click Publish Calc

Copy paste the text you see into a document on npoint.io 
<img width="274" height="35" alt="Screenshot 2026-03-29 at 9 49 36 PM" src="https://github.com/user-attachments/assets/cb6c3f74-708f-4198-b1bc-ee89c7f054c7" />

copy the npoint id from the url, the text after /docs/

Your calc can now be viewed at https://hzla.github.io/Dynamic-Calc-Decomps/?data=NPOINT_ID_THAT_YOU_COPIED&gen=8&types=6

Check HZLA tools discord for more info on how to configure your calc (savereader/dex integration)



