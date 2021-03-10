To use, click the icon, then click "Scan for video" and select the video you wish to create thumbs for. Then, after pressing "Generate thumbs", the video will scrub through and take a screenshot at the interval you specify.

Put all these files into one folder, enable Developer Mode in Chrome, click 'Load Unpacked' and navigate to the folder.

N.B. this extension will attempt to convert all <embed> tags to <iframe> tags. Also, play your target video before pressing the browser action button.


N.N.B. due to issues with cross-origin access, the target video may not be accessible in the page. So [this script](https://gist.github.com/crabshank/4b4fe7ee461df1dc9cfcb1d14e0f8198) injected using a Chrome extension that injects Javascript and uses:
```
  "content_scripts": [
    {
       "all_frames": true,
...
```

in the manifest.json, can print an embed src (URL) or direct link to the video in the console that you can use instead to access the video.