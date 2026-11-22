---
layout: single
title: "Creating My GitHub Pages E-Portfolio"
permalink: /github-portfolio-guide/
author_profile: true
---


# Creating my GitHub Pages E-Portfolio  

## Introduction  

For the project in Milestone I, I created a personal e-portfolio using GitHub pages. The goal was to build a professional website to introduce myself, present my academic and professional achievements and hilight projects that I have completed so far in my Master of Science in Business Analytics program at CSUSM.  
First I created a basic GitHub pages website and applied the standard **minimal** theme. After successfully publishing that version, I upgraded the website by applying the more customizeable **minimal mistakes** theme.  
This document explains the main steps that I followed to create and customize my e-portfolio.  

## 1. Creating my GitHub repository  

### - Creating the repository  

The first step in creating the website was to create a GitHub repository using the required GitHub Pages format (githubusername.github.io), **dea2001-andrea.github.io**.  Using this naming structure publishes the repository automatically as a GitHub Pages website.  

The repository was created as a public repository, the README.MD was included and I chose the MIT License for my GitHub portfolio because it is a simple and permissive open-source license that allows others to use, modify, and share the project while still requiring attribution to the original author.(MIT)  

This repository was comprised of the basic files:  
- **index.md** - Markdown file where I added my name as the header and a starter saying "This is my e portfolio!"  
- **README.md** - Markdown file that usually serves as an introduction to the project, but just contained my username to start with.  
- **LICENSE** - Information about the MIT license. 

My website could then be accessed at https://dea2001-andrea.github.io/  

### - Cloning my repository to my computer  

I installed Git and used Visual Studio Code to manage the repository locally. I cloned the created repository to my computer by opening a terminal in VSCode and using the command **git clone** followed by my repository URL:

*git clone https://github.com/dea2001-andrea/dea2001-andrea.github.io.git*  

This created a local version of my repository in VSCode that I could edit. 

## 2. Applying the Minimal Theme 

### - Downloading the Minimal Theme  

I downloaded the minimal theme from the [provided link](https://github.com/pages-themes/minimal) (GitHub) as a zip file and extracted the contents.  

### - Adding the theme files to my repository  

After extracting the theme files, I copied the files and folders in to my local GitHub Pages repository. This was the original structure of the minimal theme files:  
![Minimal theme files in VSCode](/assets/img/instruction_screenshots/minimal-theme-files.png)  

After attempting to push first changes, I was faced with errors. I removed the **Gemfile**, **jekyll-theme-minimal.gemspec**, and **.github/workflows/ci.yaml** because they were intended for developing and testing the Minimal theme. The Gemfile and .gemspec caused a GitHub Pages dependency warning stating that the github-pages gem could not satisfy the required dependencies, while the CI workflow caused a “Permission denied” error when it tried to run the theme’s testing scripts.  

I also removed any other .yml and .md files that were not necessary for the structure of my portfolio. The ones I kept were _config.yml, index.md, and my original README.md.  

During the process of making initial changes to my repository, I used the following commands in the vscode terminal:  

- **git add** to stage any changes made for the next commit  
- **git commit -m "commit message"** to make commits and the apropriate message to reflect the changes made  
- **git push** to send changes made locally to the matchig repository on GitHub   
- **git status** to check the changes made since the previous commit, for example which files were added, removed, which are staged...  

### - Configuring the minimal theme  

The **_config.yml** controls important website settings. For the original minimal theme, I changed the title to my name, and the description to contain my program. 

### - Adding my headshot  

The minimal theme included a default logo image. I replaced that image with my own professional photo.  

The minimal theme default logo image was stored in the **assets** file. I removed the logo, and added my own picture to the file, which I saved as **logo.png** as this name of the file was already referenced in the  **_config.yml**.  

![Assets folder](/assets/img/instruction_screenshots/assets-screenshot.png)  ![Configuration in _config.yml](/assets/img/instruction_screenshots/config4logo.png)  

If the file for my picture had a different name, I would have had to replace it in the **_config.yml** logo section. 

## 4. Creating the portfolio content

I edited the **index.md** file in my repository to turn the default template in to a professional portfolio homepage.  

I included information about my:  
- MS in Business Analytics program at CSUSM  
- Academic background  
- Professional experience  
- Business analytics skills acquired so far  
- Technical skills  
- Areas of interest  

To make the portfolio easy to read and in order to hilight important parts, I used several markdown techniques, including: Headers, Bold text, italic, lists, links and inline code. 

While writing the portfolio content in VSCode, I used the preview function for my markdown file to make sure everything looked right before the commit. 

## 5. Publishing and Testing the minimal theme website  

After making changes, I used Git to publish them. 

**git add .** to stage all of the changes made to the *index.md*, *_config.yml* after deleting the necessary folders.  
**git commit -m "Adding complete portfolio"** to commit the changes made  
**git push** to send the changes to the repository on GitHub  

I kept track of the Actions section in the GitHub repository to confirm that GitHub Pages build and deployment completed successfuly, because that is where I saw errors when trying to make initial commits.  

After this completed, I opened my live website to confirm that the changes run correctly. 

## 6. Changing the theme to Minimal Mistakes  

After successfully creating a stable version of my GitHub Pages portfolio with the minimal theme, I decided to further upgrade my portfolio by applying the minimal mistakes theme, which allows more customization, and creating different pages for your website. 

The Minimal mistakes theme is available [here](https://github.com/mmistakes/minimal-mistakes). (GitHub)

In order to successfully apply the theme, I used the guide available [here](https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/)  (GitHub)  

### - Creating a separate Git branch  

Before changing themes, I created a separate Gut branch to keep my working Minimal theme safe. I created the branch using:  
**git checkout -b minimal-mistakes**  
This allowed me to experiment with applying a new theme while keeping working website on my main branch.  

If I needed to switch between the two brances at any point, I could use:
**git checkout main** or **git checkout minimal-mistakes**  

## 7. Setting up minimal mistakes  

### Adding minimal mistakes files and initial setup   

I downloaded the zipped theme files from the link provided above, extracted them all and then Put them in my repository.  

The theme setup page lists the following uneccesary files which were deleted (GitHub):  

- editorconfig
- .gitattributes
- .github
- /docs
- /test
- CHANGELOG.md
- minimal-mistakes-jekyll.gemspec
- README.md
- screenshot-layouts.png
- screenshot.png  

I kept my original README.md, index.md, License, and assets folder where my headshot was stored.  

### - Updating the _config.yml  

I replaced the old minimal co figuration with the settings for minimal mistakes. The new configiration included information such as:  

- Website title "Andrea Stanić"
- Portfolio subtitle  "Business Analytics Portfolio"
- GitHub Pages URL  "https://dea2001-andrea.github.io"
- Repository name  "dea2001-andrea/dea2001-andrea.github.io"
- Minimal Mistakes remote theme  "mmistakes/minimal-mistakes@4.28.1"
- Author information  
- Profile image (same location as in the previous setup) "/assets/img/logo.png"  
- Including plugins "jekyll-include-cache" 

The important steps in configuring the file were enabling the author profile so that the set up picture and information could appear, using the remote theme and enabling the plugin.  

## 8. Creating the website navigation  

Minimal mistakes supports multiple pages and uses a navigation menu that can be added here: **_data/mavigation.yml**. 

I edited this file to create links for Home, Projects and Resume. The navigation file looked like this: 

main:
  - title: "Home"  
    url: /

  - title: "Projects"  
    url: /projects/

  - title: "Resume"  
    url: /resume/  

This created the necessary navigation menu at the top of the website:  
![Navigation Menu](/assets/img/instruction_screenshots/nav_menu.png)

## 9. Creating the portfolio pages  

### - Homepage  

In contrast to the minimal theme, where the index.md contains all the information from the portfolio, in the minimal mistakes it serves as the homepage. In this case, i included a short introduction, areas of interestm techincal skills and links leading tp my projects and resume.  

### - Projects page  

I created a new markdown file **projects.md** to hiliight my Business Analytics projects so far.  

This page is meant to show how I have applied the concepts I have learned during my graduate studies, and contains the same informtion as the projects section in the old index file.   

![Projects page](/assets/img/instruction_screenshots/projects.png)  

### - Resume page  

I created another markdown file to edit my resume page. The resume section on my website is where my professional and academic background can be seen. 

![Resume page](/assets/img/instruction_screenshots/resume.png)  

## 10. Testing the minimal mistakes theme  

I temporarily configured the GitHub pages to publish from minimal-mistakes branch so that I could check the layout, profile image, navigation...  

I did that by opening my repository on GitHub, navigating to the settings, then to pqges, and then in **build and deployment** *branch* section I selected minimal-mistakes branch from the dropdown menu. 

![MM testing](/assets/img/instruction_screenshots/mmtest.png)  

Testing this I discovered that my _data folder was only in  my VSCode folder structure, but not pushed to my GitHub repository, so the layout was not working. After fixing this, the brances could be merged. 

## 11. Merging minimal mistakes and main branch  

To merge these two branches, I had to return to the main branch using code **git checkout main** .  
Then **git merge minimal-mistakes** brought all of the completed minimal mistakes changes to the main branch.  
Finally, I used **git puh** to update the merge on GitHub too, and trigger GitHub pages to rebuild the website from the newest configuration. 

The final website has my main information, Title, profile picture, and projects and resume page.   

![Homepage](/assets/img/instruction_screenshots/homepage.png)  

## Conclusion  

Creating this portfolio required a lot of trial and error, but it gave me valuable practical experience using Git, GitHub, GitHub Pages and jekyll themes.  
Through the process, I learned how the website files are structured and how Git tracks and publishes changes. I can now confidently update any part of my website whenever I need to.  
The final website is a great place to continue adding my Business Analytics projects, technical skills and professional accomplishments as I progress through my master's program.  


## References  

1. MIT Technology Licensing Office. “Exploring the MIT Open Source License: A Comprehensive Guide.” Retrieved October 23rd, 2026. [link](https://tlo.mit.edu/understand-ip/exploring-mit-open-source-license-comprehensive-guide)
2. GitHub Pages. “Minimal theme.” Retrieved October 24th, 2026. [link](https://github.com/pages-themes/minimal)
3. Minimal Mistakes. “Minimal Mistakes Jekyll Theme.” Retrieved October 24th, 2026. [link](https://github.com/mmistakes/minimal-mistakes)
4. Minimal Mistakes. “Quick-Start Guide.” Retrieved October 24th, 2026. [link](https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/)