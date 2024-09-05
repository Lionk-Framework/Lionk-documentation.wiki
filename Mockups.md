# Lionk Application Mockup

## 0. Introduction

This document describes the mockup of **Lionk application**. The mockup is a visual representation of the application's user interface. It is used to give an idea of what the application will look like and how it will function. The mockup is not a final design, but rather a starting point for further development.

## 1. Dashboard

Just after logging in, the user arrives on the application's homepage. This page features a left sidebar navigation menu that allows the user to navigate between different sections of the application. The homepage also displays a dashboard with information about imported plugins.  

![dashboard](https://github.com/user-attachments/assets/1b56271f-64ef-475f-8f3e-9a2ca87e0376)

The right part is a window that displays the different pages of the application. We are currently on the `Dashboard` page.

This page shows all the plugins imported by the user. There are currently none. By clicking the `Add Plugin Button` in the center of the window, the user can import a plugin.

## 2. Add Plugin

After clicking the `Add Plugin Button`, a modal window opens. This window allows the user to import a plugin from the plugins listed in the system. The user names the plugin to import and clicks `Add`.

![addplugin](https://github.com/user-attachments/assets/a820cdfa-c001-4ee6-a0b9-ffab3d4d8f50)

## 3. Plugin Specific Configuration Page

Now that the user has imported a plugin, they can configure the specific settings of the plugin. To do this, they click on the imported plugin. A new page opens, displaying the specific settings of the plugin.
Here is a fictitious example of `Clock.dll`, a plugin that allows displaying a clock on the application.
Its configuration allows setting the time format and choosing whether to hide the date.

![configplugin](https://github.com/user-attachments/assets/0a09be2c-6024-41d5-b91a-6b8466dfcfff)

## 4. Dashboard with Clock Plugin

Here is our new Dashboard, with the `Clock.dll` plugin imported and configured. The clock is displayed at the top left of the page.

![newdashboard](https://github.com/user-attachments/assets/73fe8bc4-06af-4548-89c0-d569cde5bccf)

Now let's add another plugin.

## 5. Rpi Plugin

As our application is hosted on a `Raspberry Pi`, we have developed a plugin to access the `GPIO` of the `Raspberry Pi` and read `DS18B20` type temperature sensors, which we named `RPItemp`.

![addrpi](https://github.com/user-attachments/assets/31239197-3310-4abf-a4d9-2a13f2e7c393)

We will now configure the sensors to read.

![addsensor](https://github.com/user-attachments/assets/0aeab454-efc9-4e8a-a4d0-ad59149dc81a)

We have added two sensors, the `28-00000a3b1b12` sensor which we named `Chimney` and the `28-00000a3b1b3d` sensor which we named `Hot water`. We can now see the values of these sensors on our Dashboard.

![rpidashboard](https://github.com/user-attachments/assets/e44aaa44-f989-4b2f-afcd-b2234f1bf2a6)

Let's now configure the notifications.

## 6. Notification Configuration

We have selected `Notification` in the left sidebar navigation menu.

![notification](https://github.com/user-attachments/assets/462434c8-458c-4470-90ae-b14dc949bf2a)

On this page, we see two lists. One listing the plugins that can create notifications, and the other listing the plugins used as `channels` to send notifications.

In our case, we have enabled notifications for the `Chimney` sensor via the `Discord` channel.

But we also want to receive emails. We will add a plugin for this.

By pressing the `+` button next to the channels, a modal window opens with a list of the system's channels. We will select `Mail` and give it a name.

![selectchannel](https://github.com/user-attachments/assets/6106b294-c474-45bf-b334-b78e9c99f0fe)

We now have a new `Mail` channel that we will configure.

![emailconfig](https://github.com/user-attachments/assets/a28d25e7-628d-4247-828c-fd5571024faa)

If the email channel is enabled on the notification page, messages from `Chimney` will also be sent by email.

## 7. Conclusion

This document gives an overview of the application's functionality and shows that the developer can create a plugin and easily add it to the application.
