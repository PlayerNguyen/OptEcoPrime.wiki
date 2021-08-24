# Move from OptEco to OptEcoPrime
OptEcoPrime already supports moving your data from OptEco with only a few steps. First, you will need to determine your storage type from Config.yml of OptEco. 

## SQLite
If your storage type is SQLite, please follow those steps
- Step 1: Open config.yml in folder OptEco, then determine a current account table name via `Settings.SQL.Table.Accounts`

![Account Table Name](https://i.ibb.co/c8q0Q8X/A-nh-chu-p-Ma-n-hi-nh-2021-08-24-lu-c-11-24-33.png)

**Ensure that you remember your `Accounts:` section**

- Step 2: Turn on a development (`Debug`) mode in OptEcoPrime (`Settings/Settings.yml`), then using `/p reload` to reload the OptEcoPrime plugin.

![](https://i.ibb.co/zbtR8Th/A-nh-chu-p-Ma-n-hi-nh-2021-08-24-lu-c-11-28-24.png)

- Step 3: Switch to console, then type a command `/p prime sqlite {Accounts}` which is configured in `Step 1`. 

In this case, I use `/p prime sqlite opteco`. It will take a while for OptEcoPrime to process. Whenever succeeded, you will see a message. 

![](https://i.ibb.co/FH1L2SX/A-nh-chu-p-Ma-n-hi-nh-2021-08-24-lu-c-11-59-24.png)

**Remember to turn off Debug mode **

## MySQL
With MySQL, it is better to rename your table as the same as configured table name in Setting/Setting.yml.