# How Documentation is Organized

The earthenterprise/docs/geedocs/docsrc/answer folder contains folders
for each major topic. These folders contain the individual rst files for
that topic.

![docFolders](https://user-images.githubusercontent.com/1726839/66417350-cb4e8900-e9cd-11e9-9d2d-18479630986d.png)

The earthenterprise/docs/geedocs/docsrc/answer folder has the index
files for all the topic folders. These index files contain a list of the
rst files for each topic in the order they should be read. These index
files create the browse order when users click through a topic using the
Previous and Next buttons.

![image](https://user-images.githubusercontent.com/1726839/66441995-0caf5a80-ea07-11e9-87cc-9c438c8271b3.png)

The earthenterprise/docs/geedocs/docsrc folder has a index.rst file that
lists all the index files for major topics. This master index creates
the table of contents users see when they click the Documentation link
at the top of the Open GEE website.

![image](https://user-images.githubusercontent.com/1726839/66442026-29e42900-ea07-11e9-8b3b-10bd70667206.png)

For example, docsrc/index.rst includes fusionTutorial.rst (the index of
the fusionTutorial folder), which includes all of the rst files under
the fusionTutorial folder.

# How to Modify or Update Documentation

-   If you are modifying content to an existing file, make the changes
    in rst syntax.
-   If you are adding a new file under existing topic, create an rst
    file under the topic folder and add that file where it belongs in
    the topic list in answer/topicName.rst, then add the content in 
    rst syntax.

# rst Syntax

rst syntax is very particular about indents and spacing, so check the
examples below and ensure that your documentation is formatted
correctly.

In the examples below, the first screenshot shows an example of rendered text
and the second screenshot shows the rst syntax that created the rendered text.

# Numbered List

Use this option when every step in a list must be completed in order.
rst format will automatically number steps if they are formatted
correctly. Please note that if the text of a steps continues onto a
second line, it must be indented so that the text aligns with beginning
of the text in the first row, not the number.

![image](https://user-images.githubusercontent.com/1726839/66442056-4d0ed880-ea07-11e9-9078-32e0cd731876.png)

1.  Start the GEE Server service.
2.  To test that globe cutting works, load the GEE Globe Cutting web
    page and either create a new portable globe or test with an existing
    globe.
3.  If you have an existing globe, click List globes and maps directory
    in the GEE Globe Cutting web page and make sure that your globe
    appears there.

# Multilevel Numbered List

Use this option when every step in a list must be completed in order,
but some steps contain multiple smaller steps. rst format will
automatically number one level of a list, but the second level must be
numbered manually. Please note that if the text of a steps continues
onto a second line, it must be indented so that the text aligns with
beginning of the text in the first row, not the number. Also, you must
leave a blank line between the different levels of text.

![image](https://user-images.githubusercontent.com/1726839/66442104-73347880-ea07-11e9-925c-262007ff1f57.png)

1.  Use either of the methods below to set up your custom folder.
    a.  Create a new folder.
    b.  Move the original folder to a storage volume.
2.  Create a symbolic link from the custom folder to the original folder
    location.

# Multilevel Numbered List with Bullets

Use this option when every step in a list must be completed in order,
but some steps contain options, not all of which must be used. rst
format will automatically number the steps if they are formatted
correctly. Please note that if the text of a step continues onto a
second line, it must be indented so that the text aligns with beginning
of the text in the first row, not the number. Also, you must leave a
blank line between the different levels of text.

![image](https://user-images.githubusercontent.com/1726839/66442158-9ced9f80-ea07-11e9-8e3e-a04c61d39b55.png)

1.  Use either of the methods below to set up your custom folder.
    -   Create a new folder.
    -   Move the original folder to a storage volume.
2.  Create a symbolic link from the custom folder to the original folder
    location.

# Bulleted List

Use this option when you have an unordered list, such as a list of
examples. Please note that if the text of a step continues onto a second
line, it must be indented so that the text aligns with beginning of the
text in the first row, not the number.

![image](https://user-images.githubusercontent.com/1726839/66442158-9ced9f80-ea07-11e9-8e3e-a04c61d39b55.png)

-   Install and configure GEE Server on the machine that will support
    users who create portable globes.
-   Identify the path to your globes folder. This can be the same mount
    point for external storage of source data or the GEE Server Publish
    Root.
-   Gain access to an account with root-level privileges.

# Multilevel Bulleted List

Use this option when you have an unordered list, such as a list of
examples, and some items have sub-items. Please note that if the text of
a step continues onto a second line, it must be indented so that the
text aligns with beginning of the text in the first row, not the number.
Also, you must leave a blank line between the different levels of text.

![image](https://user-images.githubusercontent.com/1726839/66442185-c1e21280-ea07-11e9-84c8-b2cd733342a3.png)

-   Before you begin
    -   Install and configure GEE Server on the machine that will
        support users who create portable globes.
    -   Identify the path to your globes folder. This can be the same
        mount point for external storage of source data or the GEE
        Server Publish Root.
-   First steps

# Bold Text

Use **bold text** when you are referring to an action performed by the
user. Bold button names, field names, menu commands, and non-code text
for users to enter.

![image](https://user-images.githubusercontent.com/1726839/66442206-da522d00-ea07-11e9-9375-f2d897b99479.png)

If you have an existing globe, click **List globes and maps directory**
in the GEE Globe Cutting web page and make sure that your globe appears
there.

# Italic Text

Use *italic text* when you wish to emphasize something. Some users find
italics difficult to read, so use italics sparingly.

![image](https://user-images.githubusercontent.com/1726839/66442229-f3f37480-ea07-11e9-9359-b6657204dc44.png)

If you have an existing globe, click List globes and maps directory. in
the *GEE Globe Cutting* web page and make sure that your globe appears
there.

# Code-Formatted Text

Use `code-formatted text` when you are listing a file path, file name,
or command for users to enter. There are several different ways to
format code, depending on how it is presented.

-   **Inline code** appears in the middle of a sentence.

    ![image](https://user-images.githubusercontent.com/1726839/66442281-256c4000-ea08-11e9-8fc6-b2d3f54f5a34.png)

By default, GEE Portable stores cut globes in the Apache Document root
of the GEE Server at `/opt/google/gehttpd/htdocs/cutter/globes`.
However, you can move the portable globes folder to a custom location.

-   **Single-line code** appears on its own line. You must leave empty
    lines before and after the code.

    ![image](https://user-images.githubusercontent.com/1726839/66442308-3c129700-ea08-11e9-9c3e-c41cc4d94d4f.png)

1.  Use either of the methods below to set up your custom folder:
    a.  Create a new folder:

        `mkdir /gevol/src/globes`

    b.  Move the original folder to a storage volume:

        `mv /opt/google/gehttpd/htdocs/cutter/globes /gevol/src/globes`

-   **Multi-line code** requires multiple lines. To accomplish this, you
    must place the text inside a code block. You must leave empty lines
    before and after the block. To date, Open GEE has used several
    different types of code blocks:

    -   **Bash code blocks** specify BASH commands. Use this when you
        are entering a Bash command.

        ![image](https://user-images.githubusercontent.com/1726839/66442336-59dffc00-ea08-11e9-9929-aefa1c3dc0d7.png)

        ``` {.bash
        cd /gevol/assets
        for resource in `find . -type d -name \"*.kiasset\" | sed 's/.kiasset//'`
        do
        gequery --infiles $resource > filelist
        genewimageryresource -o $resource --filelist filelist
        sleep 1
        gebuild $resource
        done}
        ```

    -   **HTML code blocks** specify HTML code. Use this when you are
        entering HTML.

        ![image](https://user-images.githubusercontent.com/1726839/66442354-7419da00-ea08-11e9-90a4-313f9d0fb4ff.png)

    ``` {.html}
    <html>
       <head>
          <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
          <style type="text/css">
             html { height: 100% }
             body { height: 100%; margin: 0px; padding: 0px }
             #map_canvas { height: 100% }
             </style>
          <title>Hello World - GEE 2D Map Example</title>
    ```

    -   **Perl code blocks** specify Perl code. Use this when you are
        entering Perl commands.

        ![image](https://user-images.githubusercontent.com/1726839/66442378-8b58c780-ea08-11e9-8b01-09027b884c16.png)

    ``` {.perl}
    #!/usr/bin/perl
    #
    # Do you want to back up your vector project or duplicate it as a new project?
    #
    use File::Path;
    use File::Copy;

    # Read in the vector project to be backed up and the directory to
    # write the scripts and files to.
    if ($#ARGV != 1){ usage(); exit; }
    $vector_project = $ARGV[0];
    $output_dir = $ARGV[1]; chomp( $output_dir );
    ```

    -   **XML code blocks** specify XML code. Use this when you are entering
        XML.

        ![image](https://user-images.githubusercontent.com/1726839/66442405-a1ff1e80-ea08-11e9-848c-eb98dc8987e9.png)

    ``` {.xml}
    <TaskRule>
       <taskname>ImageryPacketLevel</taskname>
       <inputConstraints/>
       <outputConstraints/>
       <cpuConstraint>
          <minNumCPU>2</minNumCPU>
          <maxNumCPU>2</maxNumCPU>
       </cpuConstraint>
    </TaskRule>
    ```

    -   **Unspecified code blocks** do not specify a code type. When in
        doubt, use an unspecified code block.

        ![image](https://user-images.githubusercontent.com/1726839/66442430-bc38fc80-ea08-11e9-9868-089ad2121733.png)

    ``` {.none}
    sudo /etc/init.d/geserver stop
    sudo /etc/init.d/geserver start
    ```

    More information on code blocks can be found [here
    \<https://sublime-and-sphinx-
    guide.readthedocs.io/en/latest/code\_blocks.html\>]().

# Add an Image

Images are most often screenshots of steps in the instructions.
Inserting images is a three-step process.

1.  First, add the image to the appropriate folder. Images are kept in
    the earthenterprise/docs/geedocs/docsrc/art folder, with subfolders
    for the topics.

2.  Next, enter the image details in a directive at the end of the
    document: an image alias, its path, and dimensions if you wish to
    resize the image.

    ![image](https://user-images.githubusercontent.com/1726839/66442461-e094d900-ea08-11e9-9c49-7c97b8a9d9a3.png)

3.  Last, enter the image alias in the appropriate location in the
    documentation, remembering to leave empty lines before and after if
    it is on its own line.

    ![image](https://user-images.githubusercontent.com/1726839/66442480-f6a29980-ea08-11e9-8401-ddceeeaa6a8b.png)

    ![image](https://user-images.githubusercontent.com/1726839/66442512-18038580-ea09-11e9-99b8-f8b2158cf5f5.png)

# Tables

Tables must be formatted carefully, with close attention paid to indents
and spacing. Tables should not have a title if they would have the same
title as the section they occur in.

![image](https://user-images.githubusercontent.com/1726839/66442538-2fdb0980-ea09-11e9-84d3-ca3b557c188e.png)

# External Hyperlinks

External hyperlinks follow a standard format, requiring link text and a
URL.

![image](https://user-images.githubusercontent.com/1726839/66442573-4ed99b80-ea09-11e9-9ffd-61af7a6a13cd.png)

Click [here](https://github.com/google/earthenterprise/wiki) to view the
Open GEE wiki.

# Link to a Documentation Page

You can insert a cross-reference to another page in Open GEE\'s
documentation. There are two formats you can use:

-   If you wish to use the page title as the link text:

    ![image](https://user-images.githubusercontent.com/1726839/66442598-6a44a680-ea09-11e9-9787-ee73e727402e.png)

    For more information about GEE commands, see the [Command Reference](http://www.opengee.org/geedocs/5.3.3/answer/fusionAdministration/commandReference.html).

-   If you wish to use your own text as the link text:

    ![image](https://user-images.githubusercontent.com/1726839/66442628-8a746580-ea09-11e9-9df4-1873f9ac09b2.png)

    Click [here](http://www.opengee.org/geedocs/5.3.3/answer/fusionAdministration/troubleshootPushPublishIssues.html)
for information about troubleshooting push and publish issues.

# Link to a Specific Location on a Documentation Page

You may also insert a cross-reference to a specific location on another
page in Open GEE's documentation. It is a two-step process.

1.  First, you must place a label at the destination location.

    ![image](https://user-images.githubusercontent.com/1726839/66442665-ab3cbb00-ea09-11e9-8c18-f2f71754610b.png)

2.  Next, you insert the cross-reference.

    ![image](https://user-images.githubusercontent.com/1726839/66442687-bee82180-ea09-11e9-97a3-d53f0c95d4dd.png)

    [Useful resources
    \<http://www.opengee.org/geedocs/5.3.3/answer/portable/portableDeveloperGuide.html\#useful-
    resources-portable-developer\>]()

# Create a Heading

Headings in the documentation typically take two forms. There are main
headings, which are title case, and sub-headings, which are sentence
case. Both are tagged the same way.


**Custom Globes Folders**

![image](https://user-images.githubusercontent.com/1726839/66442718-e8a14880-ea09-11e9-8a04-5c39fd472eb0.png)

**To create a custom globes folder**

![image](https://user-images.githubusercontent.com/1726839/66442740-fc4caf00-ea09-11e9-8424-98910e7d984c.png)

# Add a Note, Tip or Warning

Notes, tips, and warnings are informational messages that appear in a
window on the screen. Use them when you wish to call particular
attention to something.

-   Add a Note

    ![image](https://user-images.githubusercontent.com/1726839/66447920-c7e2ee00-ea1d-11e9-9d93-e6793a70fc38.png)

    ![image](https://user-images.githubusercontent.com/1726839/66448103-77b85b80-ea1e-11e9-9326-4772050a13f4.png)    

    -   Add a Tip

    ![image](https://user-images.githubusercontent.com/1726839/66448055-4770bd00-ea1e-11e9-81c5-acf7004e269b.png)

    ![image](https://user-images.githubusercontent.com/1726839/66448136-99194780-ea1e-11e9-872b-b9e121b06faa.png)

-   Add a Warning

    ![image](https://user-images.githubusercontent.com/1726839/66447992-0bd5f300-ea1e-11e9-8156-877dce6fde66.png)

    ![image](https://user-images.githubusercontent.com/1726839/66448171-b5b57f80-ea1e-11e9-897c-6e703981105c.png)

    warning text
    :::

# Add a Page Title

Page titles are displayed at the top of each page. They should be used
as a short summary of the page contents. As well, if you are creating a
new page, the file name should be based on the page title.

![image](https://user-images.githubusercontent.com/1726839/66442771-22724f00-ea0a-11e9-9946-53cc55936dad.png)

# Add an Index Entry

Topics must be manually tagged to appear in the index. Typically, only
rubric topics appear in the index and entries are limited to nouns.

![image](https://user-images.githubusercontent.com/1726839/66442843-8e54b780-ea0a-11e9-8d1f-7e66880658a3.png)

![image](https://user-images.githubusercontent.com/1726839/66442861-a62c3b80-ea0a-11e9-89b9-660792338af6.png)