Release [v1.1.1](https://github.com/Zibbp/ganymede/releases/tag/v1.1.1) includes support for better notifications. The previous single webhook url in `config.json` will be migrated over to the new standard once your container is upated.

## Information

There are currently four customizable notifications, `live archive success`, `video archive success`, `error` and `is live`. Each notification supports a distinct webhook url and template, each notification can also be enabled or disabled.

To edit the notifications visit Admin > Settings and click on the "notifications" button.

Within the drawer you will be able to modify each notification. Only webhook and [Apprise](https://github.com/caronc/apprise-api) (more information below) URLs are supported.

![image](https://user-images.githubusercontent.com/21207065/204053025-79fe2743-fa6e-4c2e-a74a-51b1955c2fb8.png)

## Apprise

If you would like more than webhook support for notifications, you can setup an [Apprise-API](https://github.com/caronc/apprise-api) container. This will allow you to forward the Ganymede webhook to a large number of services which can be found at [Apprise's Wiki](https://github.com/caronc/apprise/wiki#notification-services).

To use Apprise, in Ganymede enter the following for the webhook URL: `http://IP:PORT/notify/apprise` or `https://apprise.domain.tld/notify/apprise`. Where `apprise` is the configuration name you created.
![image](https://user-images.githubusercontent.com/21207065/204053370-d912d215-b7f4-40ff-b42d-bd2d46f001ea.png)

