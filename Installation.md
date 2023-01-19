See the instructions on how to setup Noted for your OS below.

NOTE: Make sure to set all time related settings (time, date, timezone, etc.) correct on your computer, as Noted depends on it to work correctly.

## Docker
Replace the timezone value (`TZ=`) to the [TZ database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) of your timezone!
```bash
docker volume create noted-db
docker run -d \
	--name noted \
	-v noted-db:/app \
	-e TZ=Europe/Amsterdam \
	-p 8080:8080 \
	mrcas/noted:latest
```

## Linux
```bash
sudo apt-get install git python3-pip
sudo git clone https://github.com/Casvt/Noted.git /opt/Noted
cd /opt/Noted
python3 -m pip install -r requirements.txt
python3 Noted.py
```

## MacOS
```bash
sudo apt-get install git python3-pip
sudo git clone https://github.com/Casvt/Noted.git /opt/Noted
cd /opt/Noted
python3 -m pip install -r requirements.txt
python3 Noted.py
```

## Windows
1. Install python [in the Microsoft Store](https://www.microsoft.com/store/productId/9PJPW5LDXLZ5)
2. Install pip [using these instructions](https://www.liquidweb.com/kb/install-pip-windows/)
3. Download the latest release here: [https://github.com/Casvt/Noted/zipball/master](https://github.com/Casvt/Noted/zipball/master)
4. Extract the ZIP file
5. With the folder open, right click and select `Open in Terminal`.
6. Type the following command:
```bash
python3 -m pip install -r requirements.txt
```
7. Type the following command:
```bash
python3 Noted.py
```