Netlify CMS is the Content Management System we use to update and edit page content.

It is highly configurable, and any page we add can be edited in the CMS. An important thing to note is that even though Netlify CMS is extremely flexible, the developer on the team is responsible for ensuring that the front matter fields and content that need to be editable are present in the configuration file.

Quick Refs:

[How to create a new page](#how-to-create-a-new-page)

[How to change the workflow status of a page](#how-to-change-the-workflow-status-of-a-page)

[How to edit a page's body content](#how-to-edit-a-pages-body-content)

[How to edit a page's front matter](#how-to-edit-a-pages-front-matter)

Long Form Docs:

[Content Editor documentation](#content-editor)

[Workflow Section](#workflow-section)

[Media Assets](#media-assets)

[Developer/Configuration documentation](#configuration)

[Netlify CMS Documentation (external)](https://www.netlifycms.org/docs/intro/)

***

### How to create a new page

There are a few ways to create a new page:

1. Quick Add: in the header of the page, click the 'Quick Add' button on the right hand side of the screen. The button will provide a drop down of all of the sections that you can add a page to. Select one and begin editing!

<img width="185" alt="Screen Shot 2022-10-13 at 12 25 43 PM" src="https://user-images.githubusercontent.com/14644234/195652693-c9174c44-52c2-4ab3-917e-a6447e0feae6.png">

2. New * button: In the Content Section of the site, once you have selected a collection that you want to work within, you can click the black New * button. The asterisk is the name of the collection you happen to have selected. This will create a new page for you to edit.

<img width="713" alt="Screen Shot 2022-10-13 at 12 25 59 PM" src="https://user-images.githubusercontent.com/14644234/195652739-d929e99e-4d7f-40bf-aa5a-7bfc1ee102d9.png">

3. New Post button: On the Workflow page, you can click the 'New Post' button get a drop down selector for all of the available collections. Select the collection you want to add a page to.

<img width="225" alt="Screen Shot 2022-10-13 at 12 25 50 PM" src="https://user-images.githubusercontent.com/14644234/195652779-e6098e43-f001-4abb-b925-8cfcc8553c8e.png">

### How to change the workflow status of a page

You can change the workflow status of a page either when editing the page itself, or by navigating to the Workflow section of the CMS. 

To change the workflow state while editing the page, simply click the Status dropdown button in the page header and select the new state you'd like to move to.

<img width="914" alt="Screen Shot 2022-10-13 at 12 31 21 PM" src="https://user-images.githubusercontent.com/14644234/195654298-efe1740f-b54e-41fb-be8c-97c1146303f6.png">

You can also change the workflow status of a page in the Workflow section. Simply drag the box representing your changes into the proper column. 

<img width="1407" alt="Screen Shot 2022-10-13 at 12 31 11 PM" src="https://user-images.githubusercontent.com/14644234/195654567-82113ec4-cc17-4ebf-8bb2-a70a61be62a5.png">
 
### How to edit a page's body content

To edit a page's body content, simply select the Collection that the page is in on the Content section of the CMS. Then click the page you would like to edit. In the left hand editing pane, scroll down until you see a section titled 'Body Content' (or just 'Body' on some pages). Start editing here. Don't forget to click Save to save your changes.

![Screenshot 2022-10-13 at 11-38-04 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195654860-5be42d8d-7079-47e3-b3ff-25fd8b3c90c0.png)

### How to edit a page's front matter

To edit a page's front matter, simply select the Collection that the page is in on the Content section of the CMS. Then click the page you would like to edit. In the left hand editing pane, you can start editing any section that is not labelled 'Body' or 'Body Content'. All of those sections will be front matter. 

![Screenshot 2022-10-13 at 10-54-18 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195655122-19f4eaab-e3b6-4945-b1e7-a98c981a8ae7.png)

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

The body content is editable either via a Rich Text editor, or if you are comfortable, via Markdown. You can toggle between Rich Text and Markdown using the purple toggle switch In the upper right hand corner.

![Screenshot 2022-10-13 at 11-38-04 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195642197-f9254e53-7585-42d8-a33e-c62ab711b2c0.png)

#### Preview Pane

Netlify generates a bare-bones preview of the page in the right hand side of the Content Editor page. The preview will not render any [Markdown Widgets](https://github.com/usdoj-crt/beta-ada/wiki/Markdown-widgets) as that must happen at build time. 

You can also hide the preview by clicking on the eye icon on the right-hand side of the page. 

![Screenshot 2022-10-13 at 11-38-11 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195642247-8552bd87-29d4-4cab-9e9b-6bc6fcb3e138.png)

***

### Workflow Section

The workflow section allows content authors/editors to control the approval process of their edits. 

When you either create a new page or edit an existing one, once your changes are saved, you'll see them here.

![Screenshot 2022-10-13 at 11-46-15 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195646119-0dd29797-f56b-4236-a36d-82181efa523c.png)

Any new changes will be listed in the 'Drafts' section. 

![Screenshot 2022-10-13 at 11-47-48 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195646234-d8e1e3f7-dd12-4068-9848-d2db9f4a79f0.png)

When you create these changes, a new pull request will be created on Github:

![Screenshot 2022-10-13 at 11-47-57 usdoj-crt_beta-ada ADA gov beta site](https://user-images.githubusercontent.com/14644234/195646388-752de424-9a88-4406-a918-6aa538665e49.png)

A label will be added to the Pull Request indicating it's status in the workflow.

Once the changes are ready for review, you can drag the box from the Drafts column to the In Review column. The pull request on Github will be updated appropriately. 

![Screenshot 2022-10-13 at 11-48-14 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195646675-b1042fe0-9382-451c-90f5-dcbbd20fbbac.png)

![Screenshot 2022-10-13 at 11-48-27 Pull requests · usdoj-crt_beta-ada](https://user-images.githubusercontent.com/14644234/195646708-5200eb7a-6331-443f-905b-7519ee41b51c.png)

Once review is complete, you can then move the item from the In Review Column to the Ready column. 

![Screenshot 2022-10-13 at 12-04-28 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195649578-b11d1444-c3b3-41f0-bc5f-b86c6b3a1959.png)

![Screenshot 2022-10-13 at 11-49-04 Pull requests · usdoj-crt_beta-ada](https://user-images.githubusercontent.com/14644234/195649644-d407bc48-47a2-4814-820d-f3300501652a.png)

You can also change the Workflow status from within the Content Editor screen. Simply click the Status drop down selector and change the status there.

<img width="967" alt="Screen Shot 2022-10-13 at 12 01 15 PM" src="https://user-images.githubusercontent.com/14644234/195647701-8c25977b-db07-4858-90ce-79dd2325a2e3.png">

Once your changes are approved, you can make them live by clicking the "Publish" button.

Well done!

***

### Media Assets

The media assets section is pretty straightforward. It allows you to upload, download, copy and delete images and other media assets. An important note is that the folder this is tied to is the /_assets/images folder. This folder is not appropriate for uploading PDFs. You will need a developer to upload pdfs. 

![Screenshot 2022-10-13 at 13-21-15 Beta-ADA Content Manager](https://user-images.githubusercontent.com/14644234/195664170-74b928c1-904b-4bb9-83bb-073d988b883f.png)

***

### Configuration

The configuration settings for Netlify CMS are located in /admin/config.yml

You don't want to touch any of the values unless you really need to. In most cases you'll need to add new fields to pages when they are added or changed. To do this you'll need to edit the specific values for the page(s) you want to change. These settings are in the 'Collections' array. 

- Each Collection has a 'name', a 'label' and a 'files' array associated with it. 
- The 'files' array lists all of the pages associated with that collection. 

Within each page file, there are 'name', 'label', 'file' and 'fields'. 

- 'Fields' are the editable sections of each page. This is how you can edit front matter or body content in a page.
  - Each 'Filed' must be associated with a [Netlify CMS Widget](https://www.netlifycms.org/docs/widgets/).
- 'File' points to the location of the page you are editing. 

You will need to add a new file to a collection every time a new is created. You should be able to copy the fields from existing pages and just change the 'name' and 'label' fields. 

You will also need to add new Front Matter fields as they become available. You'll have to manually add them to each page that needs them.