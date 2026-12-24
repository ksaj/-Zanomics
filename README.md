# ’Zanomics - More pizza for your dough.

A little Android app for answering one of life's more important mathematical questions: Which pizza gives you the most pizza for your money?

’Zanomics is a combination of ’za, nom and economics. Because if you're going to do maths before dinner, it might as well be delicious.

Author: ksaj
Current version: 1.7
Platform: Android 8.0 or newer (target SDK 35 / Android 15)
Distribution: Personal, sideloadable Android app. Not distributed through Google Play.

Screenshot:
<p align="center">
  <img src="screenshot.jpg" alt="Actual ’Zanomics v1.7 screenshot from my Android phone, comparing 12-inch and 16-inch round pizzas" width="360">
</p>’Zanomics v1.7 running on my phone. Both pizzas, their controls and the live results fit on a single portrait screen.
Why?
Ever stood in front of a pizza menu trying to decide whether the large pizza really is a better deal than the medium? The price difference is easy enough to figure out, but the difference in the amount of pizza is considerably less intuitive.

A 16-inch pizza isn't simply four inches more pizza than a 12-inch pizza. It's nearly 78% more pizza by surface area. And then there's the party-sized pizza, which is often advertised as square even though it's decidedly rectangular.

Some time ago, I started comparing pizza prices by the square inch. It turned out to be a surprisingly useful way of finding the best deal, but doing the calculations manually while staring at a menu isn't particularly convenient.

So, naturally, I made an app for it.
What does it do?
’Zanomics puts two independently adjustable pizzas side by side on a single portrait screen. Enter their dimensions and, optionally, their prices. Everything recalculates as you make changes. No Calculate button, no separate results page, and no fiddling around with menus.
- Compare round, square and rectangular pizzas in any combination.
- Tap the pizza illustrations themselves to increase or decrease dimensions by one inch.
- Rectangular pizzas have four directional controls and automatically change their proportions to match the dimensions.
- Enter exact dimensions manually, including a single decimal place when necessary. Whole inches are displayed without trailing zeros.
- Compare dimensions from 4 to 36 inches.
- Leave the price blank if all you want is the surface area.
- Enter a price to see the cost per square inch, displayed in cents.
- Enter both prices to automatically highlight the better deal and its percentage savings.
- Automatically adapts to screen dimensions and light or dark colour schemes.
- Works offline, with no advertising, accounts or network permissions.
There is deliberately no slice counter. How someone chooses to cut a pizza doesn't change how much pizza you're getting!

# How to use it

1. Select Round or Square for each pizza. The Square option also handles rectangles: simply enter different width and height values.
2. Tap the top of a round pizza to increase its diameter, or the bottom to decrease it. For rectangular pizzas, the top and bottom adjust the height, while the left and right adjust the width.
3. Alternatively, type the dimensions into the fields beneath the pizzas.
4. Enter the total price of each pizza in dollars and cents.
5. Compare the cost per square inch and see which pizza is better value.
The Reset button restores the default 12-inch and 16-inch round pizzas with blank prices.
A little pizza mathematics
For a round pizza with diameter d:
Area = π × (d / 2)²
For a square or rectangular pizza:
Area = width × height
And the important bit:
Cost per square inch (in cents) = 100 × price / area
The percentage savings is calculated relative to the more expensive cost per square inch, not simply the difference between the menu prices. Calculations use full internal precision, with rounding for display only.
An example
Here are three hypothetical menu prices:
Pizza	Surface area	Price	Cost per square inch
12″ round	113.10 in²	$14.99	13.25¢
16″ round	201.06 in²	$22.99	11.43¢
12″ × 12″ square	144.00 in²	$16.99	11.80¢
The 16-inch round pizza costs about 13.7% less per square inch than the 12-inch round pizza. The square pizza is also better value than the smaller round pizza, despite costing $2 more.

The cheapest pizza on the menu isn't necessarily the cheapest pizza.

Of course, this is a comparison of surface area, not weight, thickness, topping quantity or quality. A pizza can be mathematically superior and still be a terrible pizza.
Installation
Download [Zanomics-1.6.apk](Zanomics-1.7.apk) to your Android phone and open it from your Downloads folder. The APK is signed for sideloading.

Android may ask you to allow installation of unknown apps from your browser or file manager. You can disable that permission again after installation. If upgrading from an earlier compatible ’Zanomics release, the APK should install over the existing app when the signing certificate matches.

Version 1.6 has been installed and tested on my own Android phone. Android 8.0 (API 26) is the declared minimum; not every Android version or device has been individually tested.
Source code
The calculator is written in HTML, CSS and JavaScript, with an Android WebView wrapper. The pizza graphics are generated as SVG, and the branding is bundled locally. No web server is needed.
File or directory	Purpose
assets/index.html	Complete calculator, interface, graphics and embedded branding.
assets/banner.jpg	Horizontal branding artwork.
assets/splash.jpg	Launch artwork.
res/drawable/icon.png	Android launcher icon.
MainA.java	Readable Android wrapper source, adapted from the working Boozer wrapper (an earlier project.)
AndroidManifest.xml	Android package configuration reference.
repackage.py	Packaging and signing script used for v1.6.
verify.py	APK structure and v2 signature verification.
test_ui.py	Automated browser-based calculator and layout tests.
You can also open assets/index.html directly in a modern browser to experiment with the calculator without installing Android software.
Building the Android package
The released v1.6 APK was assembled using the compiled Android API 35 wrapper from my Boozer app and a resource-table template from Curb & Current. The SDK wasn't available in the build environment for this release, so the packaging script reuses those components rather than compiling Java from scratch.

To reproduce that packaging route, you need Python 3, the cryptography package, Java's jarsigner, the original template APKs and your own PKCS#12 signing key (alias zanomics).
python -m pip install cryptography
# Set ZANOMICS_KEY_PASSWORD privately in your environment first.
python repackage.py /path/to/Boozer-update-1.5.apk \
  /path/to/Curb-and-Current.apk \
  /path/to/private-signing-key.p12 Zanomics-1.6.apk
python verify.py Zanomics-1.6.apk
The template APKs are separate dependencies and are not bundled in this source archive. The readable Java and manifest are included as a starting point for a conventional Android SDK build, but that alternative build route has not been tested for this release.

A build signed with a different certificate cannot update the original installed app in place. The original private signing key and its password are not part of the public repository.
Tests
The automated UI tests use Python Playwright and Chromium. They exercise the calculations, optional prices, zero-price handling, rectangular edge controls, fractional input, reset and four portrait viewport sizes.
python -m pip install playwright
python -m playwright install chromium
python test_ui.py
About this project
This started as a small mathematical curiosity and ended up as a useful little app that I can always have on my phone. It's part of my collection of personal Android utilities, alongside Boozer and Curb & Current.

The idea is to keep it simple: two pizzas, a couple of prices, and an immediate answer. Version 1.6 is the working release with the new NOM NOM! artwork and compact banner.

’Zanomics: More pizza for your dough.

NOM NOM!
