# purgeTSS
An extension for [Titanium SDK](https://github.com/appcelerator/titanium_mobile) that provides a set of Tailwind-like classes, for example `bg-green-500` or `text-blue-900`.

**List of available classes:**
- [tailwind.tss](https://github.com/macCesar/purgeTSS/blob/master/dist/tailwind.tss)
- [lineicons.tss](https://github.com/macCesar/purgeTSS/blob/master/dist/lineicons.tss)
- [boxicons.tss](https://github.com/macCesar/purgeTSS/blob/master/dist/boxicons.tss)
- [fontawesome.tss](https://github.com/macCesar/purgeTSS/blob/master/dist/fontawesome.tss)
- [materialdesignicons.tss](https://github.com/macCesar/purgeTSS/blob/master/dist/materialdesignicons.tss)
- [Your own custom styles](https://github.com/macCesar/purgeTSS/blob/master/docs/configuring-guide.md)

It is an all-round package for all Titanium Developers who want to easily and quickly create beautifully designed mobile apps.

**Some key features of purgeTSS:**
- You can use any of the available classes in your Alloy App.
- Creates a clean `app.tss` by parsing all your XML files.
- Every default class can be customized through a simple configuration file, or you can create new classes *on-the-fly* with arbitrary values inside the `View` files.
- You can easily use Font Awesome, Material Design, Boxicons and Line Icons in Labels and Buttons.

**ALL your classes from your original `app.tss` file will be copied without purging.**