# There is a snowflake-proxy in Debian 12 !

Yes . It is a bit outdated and wasn't working for me. 
This is the reason I created the provided deb file

#  Is it easy to compile snowflake-proxy ?

If you aren't able to install go version 1.21.1 or higher NO !
Otherwise Yes !

# What are the used default values for the snowflake-proxy in this deb file  ?

-summary-interval 15m -capacity 10 -log /var/log/snowflake.log 

# Where is the file stored to change this values ? 

/usr/lib/systemd/system/snowflake-proxy.service










