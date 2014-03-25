<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>iOS requires a little extra setup to prepare your iOS dev certificate
and provisioning profile.

1. Create an app ID on the iOS developer site. Make sure the ID matches the one in your _flambe.yaml_.
2. Create a _certs/_ directory in your Flambe project.
3. On OSX, go into Keychain, right click on your iOS developer key, and export it as a .p12. Save it to _certs/ios-development.p12_. In the password dialog box, enter "password" (no quotes).
4. Download your provisioning profile and copy it to _certs/ios.mobileprovision_.

At that point, `flambe run ios --debug` should work. For more detail and how to do Step 3 on Windows, check out https://www.adobe.com/devnet/air/articles/packaging-air-apps-ios.html.

It's on the planning to streamline the iOS setup process, though it will always be a minor pain thanks to Apple. 

> Learn how to do more with your app [[using Native Extensions]]