In Hvicorn, there are some features that are not commonly used because they are in experimental status or have shortcomings. This page will list these features.


# Bypass GFW SNI blocking
Since 2024/6, hack.chat has been blocked in China using DNS poisoning and SNI filtering based on domain name. This feature can be enabled by using `hvicorn.bot.sync_client.BYPASS_GFW_SNI = True` or `hvicorn.bot.async_client.BYPASS_GFW_SNI = True` to run Hvicorn within China.
However, this feature points the connection to an IP address, which does not match the hostname, so SSL verification must be disabled, which leads to vulnerability to potential easy MitM attack.