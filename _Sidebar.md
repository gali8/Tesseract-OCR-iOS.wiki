
# Getting Started

* [Installation](https://github.com/gali8/Tesseract-OCR-iOS/wiki/Installation)
* [Using Tesseract-OCR-iOS](https://github.com/gali8/Tesseract-OCR-iOS/wiki/Using-Tesseract-OCR-iOS)
* [API Reference (CocoaDocs)](http://cocoadocs.org/docsets/TesseractOCRiOS)
* [Tips for Improving OCR Results](https://github.com/gali8/Tesseract-OCR-iOS/wiki/Tips-for-Improving-OCR-Results) 

# XCode 10
[https://stackoverflow.com/questions/52331634/xcode-10-0-gm-dyld-lazy-symbol-binding-failed-cant-resolve-symbol-cxa-gu](https://stackoverflow.com/questions/52331634/xcode-10-0-gm-dyld-lazy-symbol-binding-failed-cant-resolve-symbol-cxa-gu) by [VJ_iOS](https://stackoverflow.com/users/4140018/vj-ios)

libstdc++ is removed in iOS 12 simulator but it remains in the iOS 12.0 (device) .
So as a workaround you can add following command to your pod file if you're using Cocoapods as a dependency manager:

`post_install do |installer|
    installer.pods_project.targets.each do |target|
        if target.name == 'TesseractOCRiOS'
            target.build_configurations.each do |config|
                config.build_settings['ENABLE_BITCODE'] = 'NO'
            end
            header_phase = target.build_phases().select do |phase|
                phase.is_a? Xcodeproj::Project::PBXHeadersBuildPhase
            end.first
            
            duplicated_header_files = header_phase.files.select do |file|
                file.display_name == 'config_auto.h'
            end
            
            duplicated_header_files.each do |file|
                header_phase.remove_build_file file
            end
        end
    end
end`

# Advanced Topics

* [Advanced Tesseract Configuration](https://github.com/gali8/Tesseract-OCR-iOS/wiki/Advanced-Tesseract-Configuration)
* [Building Tesseract/Leptonica from source](https://github.com/gali8/Tesseract-OCR-iOS/wiki/Building-Tesseract-Leptonica-from-source)
* [Contributing](https://github.com/gali8/Tesseract-OCR-iOS/wiki/Contributing)