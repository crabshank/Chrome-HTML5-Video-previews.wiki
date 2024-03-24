To use, click the icon, then select the video you wish to create thumbs for (or, click "Scan for video" first). Then, after pressing "Generate thumbs", the video will scrub through and take a screenshot at the interval you specify.

Put all these files into one folder, enable Developer Mode in Chrome, click 'Load Unpacked' and navigate to the folder.

N.B.

* In the context menu for the video, will be a button to select the video, ready for creating thumbs.

* You can wheel over the button immediatelty to the left of `Clear` and the text saying `…Thumbnails every:…`, to change the interval at which thumbnails are captured. You can also wheel over the cyan scrub bar (visible when video is relocated and in one column mode), and the video itself in some instances, to jump backwards and forwards in the video.

* This extension will attempt to convert all `<embed>` tags to `<iframe>` tags. Also, play your target video before pressing the browser action button.

* Due to issues with cross-origin access, the target video may not be accessible in the page. So, the extension will allow you to open any iFrames that it could not access; opening these iFrames then working with the opened tabs will lead to better results.

* Due to issues with manifest v3, you should manually reload this extension in `chrome://extensions/` after starting Chrome.