# Adding your account to Ununsend

Ununsent can be configured by using the command `ununsend -c`.
Upon entering this command Ununsend will search the system for Facebook accounts. After that, you will be prompted to choose one account to listen to. If Ununsend can not find any account itself, you can manually enter cookies. After selecting account/entering cookies you will be asked if you want to encrypt your cookies before saving on Ununsend database. If you choose to encrypt your password you have to re-enter it every time you run ununsend to decrypt it. 

# Configuring notification for discord
You can get a message on discord if someone unsent a message.

To do this first, create a server on discord (you can use an old discord server too). If you don't know how to create a server on discord check [here](https://support.discord.com/hc/en-us/articles/204849977-How-do-I-create-a-server-).

After that, make a new private text channel.

Then, go to your server, at the top left corner you will see a dropdown menu. Click on the menu and go to Server Setting.

In server setting select ***Integrations->Webhooks->New webhook***.

After that, Name your webhook, and select the private channel you just created. Save your setting and click ***Copy webhook URL***.

This will give you a link like https://discord.com/api/webhooks/85.../e53v..... 

On Ununsend when prompted Configure discord notification? answer yes and then paste the link.

# Configuring Push Bullet notification
If you don't want to use discord or want another notification method you can use Push Bullet.

Push Bullet works on Android, Firefox, Chrome, and Windows. Download your choice from [here](https://www.pushbullet.com/apps).

After downloading, go to [https://www.pushbullet.com](https://www.pushbullet.com) and create an account. On the device you want to receive notification, sign in with the same account.

After that, go to [https://www.pushbullet.com/#settings/account](https://www.pushbullet.com/#settings/account) and click on ***Create Access Token***.

On Ununsend when prompted Configure Push Bullet notification? answer yes and then paste the access token.

## Horray! Your configuration is done. You can now run Ununsend.
