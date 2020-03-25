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
`dist` directory should be exist after this.

## Step 3) Clone & run Terra Station
```bash
git clone https://github.com/terra-project/station.git
cd station
yarn
yarn link @terra-money/use-station # To use local build of useStation
yarn start
```
Now https://local.terra.money:3000 is running local server.
You can use web version of Terra Station.

## Step 4) Clone & run station-electron (keep web version server on)
```
git clone https://github.com/terra-project/station-electron.git
cd station-electron
yarn
yarn start
```
Now an electron app is running with https://local.terra.money:3000.
You can use app version of Terra Station.