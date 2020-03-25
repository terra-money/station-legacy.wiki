## Step 1) Set local.terra.money on /etc/hosts
Add below line to /etc/hosts
```
127.0.0.1 local.terra.money
```

## Step 2) Clone & build useStation
```bash
git clone https://github.com/terra-project/use-station.git
cd use-station
yarn && yarn build
yarn link
```
You should now have `dist` directory.

## Step 3) Clone & run Terra Station
```bash
git clone https://github.com/terra-project/station.git
cd station
yarn
yarn link @terra-money/use-station # To use local build of useStation
yarn start
```
Station will be served from https://local.terra.money:3000

## Step 4) Clone & run station-electron (keep web version server on)
```
git clone https://github.com/terra-project/station-electron.git
cd station-electron
yarn
yarn start
```
Electron app will be served from: https://local.terra.money:3000.
You can use app version of Terra Station.