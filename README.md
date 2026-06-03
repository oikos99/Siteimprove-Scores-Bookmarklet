# UC Irvine Libraries Siteimprove Accessibility Scores Bookmarklet

The UC Irvine Libraries Siteimprove Accessibility Scores Bookmarklet generates a consolidated report of WCAG Level A and Level AA scores for the Libraries’ monitored websites.

The report dynamically retrieves the sites listed under **My sites** in Siteimprove. Newly added sites should appear automatically without requiring changes to the bookmarklet.

## Download and install the bookmarklet

1. Download the installer HTML file in this repository.
2. Open the downloaded HTML file in your browser.
3. Show your browser bookmarks bar by pressing `Ctrl+Shift+B` on Windows or `Command+Shift+B` on macOS.
4. Drag the **UC Irvine Libraries Scores** button onto your bookmarks bar.

You only need to install the bookmarklet once.

## Generate a report

1. Open [Siteimprove](https://my2.siteimprove.com).
2. Sign in through the normal UC Irvine SSO login process.
4. Click **UC Irvine Libraries Scores** on your bookmarks bar. (Do this while you’re on any Siteimprove page. e.g., `https://my2.siteimprove.com/Dashboard/4312...`)
6. A report window will open and load the monitored sites one row at a time.

The report highlights scores below the selected passing threshold. The default threshold is `90%`, and it can be adjusted directly on the report page.

## Security

The bookmarklet does not ask for or store your Siteimprove username, password, or API credentials.

It runs within an active, authenticated Siteimprove session and retrieves the relevant data using the access already available in your browser. The bookmarklet is intended for internal UC Irvine Libraries reporting workflows.
