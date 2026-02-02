# sd-live-smart-link
Smart link that redirects to Play Store / App Store
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SD Live App</title>

  <script>
    const ua = navigator.userAgent || navigator.vendor || window.opera;

    if (/android/i.test(ua)) {
      window.location.replace("https://play.google.com/store/apps/details?id=com.sportsdunia_app");
    } 
    else if (/iPad|iPhone|iPod/.test(ua) && !window.MSStream) {
      window.location.replace("https://apps.apple.com/in/app/sd-live-sports-scores-news/id6754451235");
    }
  </script>
</head>

<body style="font-family: sans-serif; text-align: center; padding: 40px;">
  <h2>Download SD Live</h2>
  <p>Please open this link on an Android or iPhone device to download the app.</p>
</body>
</html>
