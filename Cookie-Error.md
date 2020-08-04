If you're seeing this,

![Either change your IP address or get the request cookie from Google Scholar](https://cdn.discordapp.com/attachments/674507197467590656/738635572427489380/unknown.png)

It means your IP or Network has made a suspicious number of requests to Google Scholar. For Google to keep sending useful data, you may need to answer a captcha, or at the minimum provide your User Agent and request Cookie.

To do this, just go to any Google Scholar [search page](https://scholar.google.com/scholar?q=query), if there's a Captcha, complete the Captcha. If there's an error and no Captcha, clear your browser cookies.

![Control+Shift+Delete](https://cdn.discordapp.com/attachments/674507197467590656/738637592429592687/unknown.png)

Once you're on the results page, use the Network tab of the developer tools (`F12`) to get the request cookie. If the developer tools weren't open on page load, you may need to refresh the page after opening the Network tab. 

![Cookie and User-Agent in Network Tab scholar?](https://cdn.discordapp.com/attachments/729447429149032528/736350901425406032/unknown.png)

It should be the first document loaded, starting with `scholar?`. The Cookie and User-Agent will be in the Headers section. If you don't see it, make sure you either have `All` or `Doc` selected in the Request filter. If you still don't see it, refresh the page.

Copy+Paste these into their respective fields in the Desktop app, and type `Enter` or click `OK`. It should be good for a little while now.

If it comes up again, repeat the process above; the User-Agent will auto-fill after you've put it in at least once. If it's not making any searches in between, make sure you copied both the cookie and the user-agent correctly.

If you find this too tedious (and you're using Chrome), We made a Chrome extension that automates copying the cookie,
see [this page](https://github.com/chonger878/LiteratureReviewAPI/wiki/Chrome-extension:-Scholar-Cookie) for more information.