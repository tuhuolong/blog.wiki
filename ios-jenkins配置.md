```brew install jenkins-lts```

Execute shell
```
rm -rf build

/usr/local/bin/pod install

/usr/bin/xcodebuild clean archive -archivePath build/xxxx.xcarchive -scheme Groot -workspace xxxx.xcworkspace

/usr/bin/xcodebuild -exportArchive -archivePath "build/xxxx.xcarchive" -exportOptionsPlist Development-ExportOptions.plist -exportPath build/
```