# setup.sh
#!/data/data/com.termux/files/usr/bin/bash
pkg update -y && pkg install python -y
pip install requests colorama
curl -LO https://raw.githubusercontent.com/mroshada/ff-report-tool/main/ff_report.py
echo "python ~/ff_report.py" > $PREFIX/bin/ff-report
chmod +x $PREFIX/bin/ff-report
echo -e "\n\e[1;32mDone! දැන් 'ff-report' ලෙස ටයිප් කරන්න.\e[0m"
