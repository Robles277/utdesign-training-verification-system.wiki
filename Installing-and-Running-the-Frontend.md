## **Installing the VSCode**

We recommend installing VSCode. Though it is not required for the frontend to run, it will allow you to to follow along with our examples. The link to download this can be found [here](https://code.visualstudio.com/download).
VSCode has an "Extensions" tab on the sidebar, where there are many different available add-ons to make your development experience easier. There are many videos online that have helpful documentation on the recommended extensions, however, these are the extensions that our team recommends:
* Open in browser (by TechER) - this allows for you to open a live server version of the frontend in your very own browser
* Live Server (by Ritwick Dey) - this allows for seamless editing of the frontend in your browser, with each change you make to the code being applied instantly
* Debugger for Chrome (by Microsoft) - This will allow you to debug your JavaScript code in the Chrome browser, or any other target that supports the Chrome Debugger protocol
    * It is worth noting that Angular, by default, more or less supports these features above already.
* GitLens - Git supercharged (by Eric Amodio) - this allows you to visualize code authorship at a glance via Git blame annotations and code lens, seamlessly navigate and explore Git repositories, gain valuable insights via powerful comparison commands, and so much more

## **Installing NodeJS**

* Follow the link [here](https://nodejs.org/en/)
* Download the LTS version
* Follow the prompts, do not check the Tools for Native Modules checkbox

    <img src="https://i.imgur.com/2t4ulNM.png" alt="NodeJS" width="200"/>

* Make sure you completely close and reopen VSCode after you have installed NodeJS to refresh the built-in terminal

## **Configuring the project**

* After you have installed the app, navigate over to the Source Control tab

    <img src="https://i.imgur.com/27ql5EG.png" alt="Source Control Tab" width="200"/> or press Ctrl + Shift + G

* Select "Clone Repository"
* Paste the HTTPS clone address from this [repository](https://github.com/Micbran/utdesign-training-verification-system) (found under "Code" on the top right). This probably won't point to the right repository when all is said and done, so make sure to adjust accordingly.
* Select a location for the repository to be saved to
* Select "Open" when prompted "Would you like to open the cloned repository?" On the bottom right of VSCode
* Select View -> Terminal (Or press Ctrl + `)
* Navigate to /training-verification-ui inside the terminal (cd training-verification-ui)
* Type "npm install"
  * If there are any issues running this install, make sure that you have properly followed all the steps under "Installing NodeJS"
* Type "npm install -g @angular/cli"
* Type "ng serve"
  * If you have any issues running this command, try "npm run ng serve"
* Navigate to localhost:4200 in your browser
  * If this does not work, look at the console in VSCode, it may have been moved to a different localhost destination
