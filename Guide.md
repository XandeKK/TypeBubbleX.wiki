# Installation

To download, simply access [itch.io](https://xandekk.itch.io/typex) or the [releases](https://github.com/XandeKK/TypeX/releases/tag/1.0) page on GitHub.

No installation is required since it's portable. However, the application settings are located in the application folder on Windows or in a local directory on Linux.

| Operating System | Path                                               |
| ---------------- | -------------------------------------------------- |
| Linux            | `~/.local/share/godot/app_userdata/typex`         |
| Windows          | `%APPDATA%\Godot\app_userdata\typex`              |

Now, let's open the application.

Here's what you'll see:

![01](https://github.com/XandeKK/TypeX/assets/80427458/ef25d528-78c1-4e89-b7de-a0f30ce1c88f)

# Adding Fonts

First things first, let's start by adding some fonts to work with.

Adding fonts is simple. Just go to the menu bar, select `File`, and then click on `Fonts`.

This will open a window.

![02](https://github.com/XandeKK/TypeX/assets/80427458/80f338d7-49ef-4e8e-a378-0b0edf4dc6c1)

In the first tab, you'll manage font directories. Initially, it will be empty, so let's add some directories.

Click on the three dots to open the directory manager and navigate to where your fonts are stored.

If you're not sure where your fonts are. Refer to the table below to find the correct directory.

| Operating System | Directory                                           |
| ---------------- | --------------------------------------------------- |
| Linux            | `/home/username/.fonts` or `/usr/share/fonts`      |
| Windows          | `C:\Windows\Fonts` or `%USERPROFILE%\AppData\Local\Microsoft\Windows\Fonts` |

With the directory added, go to the second tab. Here, you'll manage which fonts will be used, as it's unlikely you'll use all available fonts.

Visually, it's obvious how to use this section, I suppose, but see the image below to understand the purpose of each element.

![03](https://github.com/XandeKK/TypeX/assets/80427458/50616b9b-0f8a-4703-ae32-1d013de16888)

1. This is an input field to search for the desired font;
2. Shows only the selected fonts;
3. Displays visual examples of the fonts;
4. This is a text input field for sample text;
5. This is a numerical input field for the sample font size;
6. List of available fonts;
7. Navigation buttons.

Now, select a font by clicking on the checkbox next to it, and voila, you'll have that font available for use.

The third tab is somewhat irrelevant, but let's take a look to understand its purpose.

This section is still in development. You can edit the font directly in the application, so you don't need to worry about changing the original font.

![04](https://github.com/XandeKK/TypeX/assets/80427458/019522ed-7b6c-4cbf-8f90-5e505c36e5aa)

1. This is an input field to search for the desired font;
2. List of available fonts;
3. This is a text input field for sample text;
4. This is a numerical input field for the sample font size;
5. This is an input field where you can give a name to the font, if it's difficult to memorize.

Select any font in this list, and you'll see a preview.

![05](https://github.com/XandeKK/TypeX/assets/80427458/33a34aa1-874a-4067-9f3f-f34f2828f055)

I'm not very willing to explain the purpose of each element, so I suggest you try it out for yourself.

Now, let's adjust some settings before we start typesetting. But first, let's take a look at the settings.

# Preferences

To access preferences, go to the menu bar, click on `File`, and then click on `Preferences`.

![06](https://github.com/XandeKK/TypeX/assets/80427458/6c826209-6c26-4da4-9ae8-6e8043521621)

In the first tab of this window, you'll find general settings, such as the font size of the application itself and the language.

If the font looks too small, you can increase it here. And if the language is not set to your native language, you can change it in this section.

Now, let's move on to the second tab.

This section will be quite useful for you.

![07](https://github.com/XandeKK/TypeX/assets/80427458/70c7baa2-841d-4146-b9fb-5c21b6e2b6ae)

You'll find options for `Manga`, `Manhwa`, `Manhua`, and `Comic`. But what are these options for?

Well, they can be useful if you're typesetting works of different styles, where you wouldn't use the same font for both. Here, you can set the default font and font size for each type of work.

That's all you need to know about this section. There are also options related to colors, but that's up to you.

Now, it's time to test the application before we proceed.

# Testing the Application

In the main area, you'll see a white square. To test, simply drag the mouse while holding down the right button over this area.

This white square is your test area.

Now, let's create a text box. To do this, hold down the `Ctrl` key and drag with the left mouse button within the white area.

After creating the box, you'll see a square, as shown in the video below.

https://github.com/XandeKK/TypeX/assets/80427458/c1cd54e6-b2e6-4350-8964-f24ffca4d3b2

Congratulations! You've created a text box. Now, let's add text to it. First, click on the box and go to the bottom left corner, as indicated in the video below, to locate the text editing area.

To move the text box, hold down the `Shift` key and drag with the left mouse button.

I won't explain all the features available to manipulate this text here, so watch the video below to see how to use them.

https://github.com/XandeKK/TypeX/assets/80427458/a848d8e3-3b7a-4a61-84ab-175cffe90298

Have you watched the video? If so, then let's start working on a work to typeset for real.

# Opening a Work

Opening a work is simple. Just go to the `File` menu and click on `Open`.

![08](https://github.com/XandeKK/TypeX/assets/80427458/0f37d465-ef42-4e93-849b-f9348acd6f70)

In the window that opens, you'll find:

1. The "Path" field is where you specify the directory where the chapter of the work is located.
2. You also need to select the style type that the work has.

## Note

It's important to follow the file organization as shown below:

```
chapter/
├── cleaned
│   ├── 01.jpg
│   ├── 02.jpg
│   ├── 03.jpg
│   ...
├── raw
│   ├── 01.jpg
│   ├── 02.jpg
│   ├── 03.jpg
│   ...
└── text.txt
```

If you need further instructions, watch the video below.

https://github.com/XandeKK/TypeX/assets/80427458/15e688c6-3020-412c-a9e8-841fca1eb843

After selecting the directory, click "Ok" to open.

Now, you'll be viewing the first chapter of the work. But how to change pages? It's simple, see the image below.

![09](https://github.com/XandeKK/TypeX/assets/80427458/f063b327-2735-4cd3-99d5-66bbacf1649d)

You'll see buttons to advance or go back pages. However, an important note: **If you make any changes and advance a page, you'll lose the changes. So, we always recommend saving before advancing**.

But how to save? Simply press `Ctrl + S` or go to the `File` menu and click `Save`. There, your changes are saved.

Now, where are these files saved?

When you access the chapter directory, you'll find two new directories, `app_files` and `images`. I'll talk about `app_files` later, so go into the `images` directory.

There you'll find the pages that were saved.

That's all.

Actually, there's one more thing. If your directory has `text.txt`, it will appear in a list below the text entry, there you can click on it to fill in the box or press `Ctrl + Spacebar`, see the video below.

https://github.com/XandeKK/TypeX/assets/80427458/49a58e5f-eb7d-43cc-9caa-584ffa318e4e

## Sharing with Another Team Member

Sometimes you need to share a project with another member of your team. To do this, just send the chapter directory

. This includes everything there because the `app_files` directory only contains information about text boxes and their effects; it doesn't store the images. So, it's important to send the complete chapter directory.

With that, I conclude this guide. If you have any questions, feel free to contact me here on GitHub, through an issue, or on Discord, at the username `xandekk`.
