Some folks are always in a location with wifi, like nursing home or assisted living. If we add an option to send sms via internet gateway, then a cell signal would not be needed. Older smartphones, such as those without 4g/5g, could be repurposed as a dedicated fall detector. For example, on 2022-05-31 the 0.2.1 release seems to run ok on a 2014-era motorola-e with android 4.4.4 This phone cannot be put on cellular network, but seems it would work fine if the app had option to send sms text with internet gateway. With 3g retirement, there are lots of such phones around that could be put to use.

Note: If you need only 1 sms per day, that is free: [textbelt.com](https://textbelt.com/)
Try it yourself, changing the 2125551212 to your own cell number!

    curl -X POST https://textbelt.com/text \
       --data-urlencode phone='2125551212' \
       --data-urlencode message='1 free textbelt per day' \
       -d key=textbelt

So the default setup would work for free if you only need 1 sms per day.

If you need more than 1 sms per day, you can replenish at $3 for 50 sms-texts with no expiration date. Textbelt is reliable and open-source on [github](https://github.com/typpo/textbelt)
