# Welcome to the Auto_SS wiki!

This is a tool for auto setting for SS. Tool is a little web-crawler that acquires SS proxy from Internet. The website providing proxies have countermeasures for DOS and CC, so that it is hard for web-crawler to get data. We resolve this problem by using **webdriver** which control browser (chrome) to verify 5-seconds-shield to visit web-site.

After gain proxy data, tool write it into config file and start SS automatically. You can visit any web-site through use ss and auto-mode of **SwitchyOmega**.