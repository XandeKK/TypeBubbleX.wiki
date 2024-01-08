Using the application is simple. To open a chapter for typesetting, go to the menu bar and click on "File," then "Open."

Clicking on "Open" will open a window.

![01](https://github.com/XandeKK/TypeX/assets/80427458/15af93f4-5ac2-4c4f-bb3a-6a78180dee85)

In the "Path" field, enter the path of the chapter to be submitted for typesetting. You can click on the three dots to open the file manager and select the directory.

---

**Note**

Regarding the organization within the directory, it should follow the example below:

```
Chapter-x/
│
├── raw/
│   ├── 1.png
│   ├── 2.png
│   └── ...
│
├── cleaned/
│   ├── 1.png
│   ├── 2.png
│   └── ...
│
└── text.txt
```

The "raw" directory is optional and contains the original images with text in the series' native language.

The "cleaned" directory is mandatory and contains images with clean speech balloons.

"text.txt" is the file containing the translation.

Regarding the naming of images in "raw" and "cleaned," they should have the same name.

The application supports only images in jpg, jpeg, png, and webp formats.

It is recommended to use jpg or jpeg for speed.

---

With the directory filled, choose the HQ style.

But what is the style for?

Well, if you perform typesetting in different styles, this can be useful. In the configuration, you can set the default font for the style, avoiding the need to constantly change fonts.

Now, with everything set up, click "OK."

## Adding Text to the Balloon

With the page open, learn how to create a text box. Press "Control/Ctrl" and drag, left-clicking. Upon doing so, you'll see a cyan rectangle. When you release the mouse button, the balloon will be created.

Now, you can move the balloon by pressing "Shift" and left-clicking.

If you have a text list, you can click on an item to fill the block, or press "Ctrl" with "Space" to fill.

![09](https://github.com/XandeKK/TypeX/assets/80427458/85217d37-f60c-4913-a00f-6814a2ad8726)

However, you may notice that there are no fonts in the application. Let's add the fonts.

## Adding Fonts

Go to the menu bar, click "File," and then "Fonts."

The following window will open.

![02](https://github.com/XandeKK/TypeX/assets/80427458/c825611b-213b-4817-92b3-fda49397eabe)

Let's explain each tab.

### Directories

In this tab, you manage the directories where the fonts are located.

If no directories are in the list, add them.

if you simply install fonts, you can put the directory below.

For Windows, there are two options. You’ll need to check where your fonts are located.

```
C:\Windows\Fonts
# or
C:\Users\USER\AppData\Local\Microsoft\Windows\Fonts
# replace "USER" with the computer's username
```

For Linux users, add this directory:

```
/home/username/.fonts
# replace "username" with the computer's username
```

After adding the directory, click "+" to include it in the list.

Now, you can choose the fonts in the "Fonts" tab.

### Fonts

![03](https://github.com/XandeKK/TypeX/assets/80427458/1fec2532-a067-4746-8085-f66fe3e8f2d1)

Here, select the fonts you want to work with to make the application faster and more organized.

If you don't know which font to choose, click "Show fonts" to view the fonts.

![04](https://github.com/XandeKK/TypeX/assets/80427458/40a5ae40-f7c7-44c2-8ecb-fff119bf56e0)

Now, go to the "Edit" tab.

### Edit

![05](https://github.com/XandeKK/TypeX/assets/80427458/10a17431-bd5a-44e5-ad3e-ff1bc4c7977b)

Here, you can change the font properties, such as making it bolder or thinner, stretching left or right, or increasing the space between letters.

It is also possible to name the font by assigning a nickname, especially useful if the font has a generic or hard-to-remember name.

If you selected a font in the "Fonts" tab, it will appear in the list. Click on it.

![06](https://github.com/XandeKK/TypeX/assets/80427458/476011a7-f51c-462d-a33f-3038cb2b1a93)

You will see "Regular," "Bold," "Italic," and "Bold Italic," each with three entries:

- **Embolden:** Used to thicken or thin the font.
- **Spacing Glyph:** Increases the space between characters.
- **Skew:** Stretches the font.

What is the usefulness of this?

Well, many fonts do not have "bold," "italic," or "bold italic." The application is required to create a faux font, and the utility of these options is to give you the ability to adjust this.

If you make any changes and like the result, click the "Save" button.

> Note: Changes affect only the application, not the original font.

Now, you are ready to start typesetting.

Before finishing, let's look at the application preferences.

### Configuring the Application

Go to the menu bar, click "File," and then "Preference."

This window will open.

![07](https://github.com/XandeKK/TypeX/assets/80427458/2f5d7078-7327-4936-af56-06c32e22eafb)

Although it is simple, it is sufficient.

Let's go to the "General" tab.

#### General

Here, you can change the application. Currently, there is only the font size, but in the future, there will be more options, such as the theme.

Let's go to "Canvas."

#### Canvas

![08](https://github.com/XandeKK/TypeX/assets/80427458/e110d6f7-439b-48fd-b6b0-74fa42898e32)

You can understand how things work at a glance, but I'll explain.

Notice that there is manga, manhwa, manhua, and comic.

Each one has two entries: "default font" and "font size."

* "Default font" is the default font for that style.
* "Font size" is the default font size for that style.

The colors at the end are not relevant, so figure it out on your own.

We finished the guide. If you have any questions or suggestions, feel free to create an issue.

Watch the video to understand how I am doing the typeset, as explaining all the details would take time, and unfortunately, I don't have that time.

https://github.com/XandeKK/TypeX/assets/80427458/b128a2cd-126b-4997-9ccc-860538461385