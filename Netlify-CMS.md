Netlify CMS is the Content Management System we use to update and edit page content.

It is highly configurable, and any page we add can be edited in the CMS. An important thing to note is that even though Netlify CMS is extremely flexible, the developer on the team is responsible for ensuring that the front matter fields and content that need to be editable are present in the configuration file.

[Content Editor documentation](#contenteditor)

[Developer/Configuration documentation](#configuration)

[Netlify CMS Documentation (external)](https://www.netlifycms.org/docs/intro/)

***

### Contents Section

#### Logging In

To use Netlify CMS you need to have access to two systems: Github and Federalist. Note that once we migrate to Cloud.gov Pages content editors will only need write access to Github. Once you have access to both systems, you can log in to the CMS by navigating to beta.ada.gov/admin. Provide your login credentials on the subsequent screens.

After logging in you should see the This page is the Contents page:
![Screenshot 2022-10-13 at 09-43-03 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195613595-5f75caf1-c75b-4b5d-a5e9-b6bfe28c3969.png)

We will now step through each page section in detail.

##### Header

![Screenshot 2022-10-13 at 10-15-16 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195621818-f0a17491-cd01-4cb9-a94c-1cb06825464d.png)

The Header stays consistent across each of the page sections. It allows you to access the three main sections of the CMS: Content, Workflow and Media. 

Content allows you to edit the content on any page we have on the site.
Workflow allows content publishers to track the state of any particular change, from draft to review to published.
Media allows users to upload and other media to the site as well as download any media content you would like.

##### Collections

![Screenshot 2022-10-13 at 10-15-26 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195627427-0195d793-7734-4ec9-b6cf-f49a20039540.png)
 
On the Content page you will see a box on the left-hand side of the screen titled "Collections". All of our site pages are grouped into collections. These collections correspond to different sections on the site, and are grouped thematically. The Pages collection is for any top-level page that is otherwise ungrouped. Clicking on one of the collections will open it in the CMS and you will be able to select an individual page to edit.

##### Individual Pages section

![Screenshot 2022-10-13 at 10-15-34 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195627897-a8a744d9-9137-45fb-811f-482dc8641d8d.png)

Here you can select the exact page you would like to edit. Clicking on any particular page name will open it in the Editor page.

### Content Editor

There are three sections in the Content Editor: the header, the editing pane and the preview pane.

#### Header

The header lets you know if the changes you've made have been saved, if not, if offers you the ability to save them via a 'Save' button. It also lets you change where the in the workflow process the document is. 

![Screenshot 2022-10-13 at 10-53-56 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195640901-317ef4ac-b0f6-4fee-a1aa-de03b16e34e9.png)

#### Editing Pane

The editing pane allows you to change all of the fields in the front matter of the page along with the content on the page itself. 

![Screenshot 2022-10-13 at 10-54-18 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195641040-2f82d03f-682b-4a93-adf3-ca8486d10293.png)

Each field is labelled, and those that are required are marked as such.

The page content is editable either via a Rich Text editor, or if you are comfortable, via Markdown. You can toggle between Rich Text and Markdown using the purple toggle switch In the upper right hand corner.

![Screenshot 2022-10-13 at 11-38-04 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195642197-f9254e53-7585-42d8-a33e-c62ab711b2c0.png)

#### Preview Pane

Netlify generates a bare-bones preview of the page in the right hand side of the Content Editor page. The preview will not render any [Markdown Widgets](https://github.com/usdoj-crt/beta-ada/wiki/Markdown-widgets) as that must happen at build time. 

You can also hide the preview by clicking on the eye icon on the right-hand side of the page. 

![Screenshot 2022-10-13 at 11-38-11 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195642247-8552bd87-29d4-4cab-9e9b-6bc6fcb3e138.png)

***

### Configuration