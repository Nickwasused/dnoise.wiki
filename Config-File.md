# auth
This is the auth token that you get from here `/etc/pihole/setupVars.conf` it´s called `WEBPASSWORD`.
  
# percentage_fake_data
The percentage of fake queries being sent. From 1 - 100, the default is 10.
  
# client
The IP-address of the device where the script is running e.g. 127.0.0.1 if it is the pihole itself.
  
# pihole_ip
The IP address of your pihole. E.g. `192.168.1.2`
  
# network_check_url
This is the URL where the script is checking if you have a network connection. E.g. `google.com`, `duckduckgo.com`, `twitter.com`
This url should not be in your pihole blocklist!

# maximum_network_tries
This is the number of tries for the network connection check after that the script will exit.
  
# network_retry_time
This is the time in seconds between the network checks. E.g. 10 is 10 seconds.  
E.g when network_retry_time = 10 and maximum_network_tries = 10 then there will be a network check every 10 seconds 10 times. So if your network is down then the script will run 100 seconds and exit after that,
  
# keep_database_updated
This is a boolean to toggle the Url data refresh. If true then the database will get replaced every 7 Days. Notice! You need to restart the script to redownload the Url data.  
If false then the Url data will only get downloaded once.