These downloads are for the Desktop version.

Also see the [code](https://github.com/chonger878/LiteratureReviewAPI) or [web app](http://chonger878.github.io/LiteratureReviewAPI/search)

## [Windows](https://github.com/chonger878/LiteratureReviewAPI/releases/download/v1.0.0/Scholarly.Graphs-1.0.0.Setup.exe)
Download the [setup.exe](https://github.com/chonger878/LiteratureReviewAPI/releases/download/v1.0.0/Scholarly.Graphs-1.0.0.Setup.exe) and run. The setup.exe will create a shortcut on your desktop.

## Linux
(These haven't been thoroughly tested)

[Debian](https://github.com/chonger878/LiteratureReviewAPI/releases/download/v1.0.0/scholarly-graphs_1.0.0_amd64.deb) (.deb)

[Red Hat Package](https://github.com/chonger878/LiteratureReviewAPI/releases/download/v1.0.0/Scholarly-Graphs-1.0.0-1.x86_64.rpm) (.rpm)

## MacOS
currently not supported

# Troubleshooting
For Linux, it's possible the user doesn't have permission to read from the file location that the app is installed

Running The following command in the folder of the app (probably `/usr/lib` should fix it (replace `<USER>` with the current user's name)
```
sudo chown -R <USER>: scholarly-graphs
```

![sudo chown -R <USER>: scholarly-graphs](https://cdn.discordapp.com/attachments/674507197467590656/739821270983639090/unknown.png)

If the install doesn't work, you can still use the [web app](http://chonger878.github.io/LiteratureReviewAPI/search) or you could try building the app by cloning the [electron folder](https://github.com/chonger878/LiteratureReviewAPI/tree/master/src/electron) (consider using [Git sparse-checkout](https://git-scm.com/docs/git-sparse-checkout)),
```
npm install
```
and
```
npm start
```
(You may need to write code for cross-compatibility yourself)