![](https://haritzmedina.com/icons/warning.png)

Notice that LegacyMark&Go is outdated and it's documentation won't be updated anymore. The documentation for the new Mark&Go is [here](https://github.com/haritzmedina/MarkAndGo/wiki).

This documentation, as same as the tool, is in pre-alpha release, so it could be wrong or incomplete. Please, feel free to ask any doubt to the developers via [email](mailto:haritzmedina@gmail.com), [github issues](https://github.com/haritzmedina/MarkAndGo/issues) or via [chrome store support](https://chrome.google.com/webstore/detail/markgo/kjedcndgienemldgjpjjnhjdhfoaocfa/support).

You need to have installed Mark&Go before using it. If you want to install it, please follow [this link](https://github.com/haritzmedina/MarkAndGo/wiki/How-to-install-Mark&Go%3F).

# Minimum requirements
This extension currently works on [Google Chrome](https://www.google.com/chrome/) web browser. To start using it, you must need to have a [Google Sheets](https://www.google.com/sheets/about/) account and a [Hypothes.is](https://web.hypothes.is/) account. The first time you use Mark&Go it will ask you permissions for this two services.

# Defining rubrics
The spreadsheet is where the rubrics are defined and the marks are shown in a tabular format. [Here is a template](https://docs.google.com/spreadsheets/d/13Q-Lf8DvRuhPD7SkB5J17UGewmpk3b6lb-bAhPRrB6I/edit?usp=sharing) of how to define a spreadsheet to start marking with Mark&Go. The spreadsheet format is the following:
- First column represent students.
- The rest of the columns are each competence to evaluate. (Only until a column with name "Total" is found)
- For each student, a link must be provided, where the exam is hosted at. For example: [https://drive.google.com/drive/folders/17f034xn3otZw96lJcdTKiE8gINL3j25d](https://drive.google.com/drive/folders/17f034xn3otZw96lJcdTKiE8gINL3j25d). (See compatible repositories)

To set the possible values or criteria, in the 2º row clicking on right click, you can set which one is the range value for each competence.

![Configuring data validation](https://image.ibb.co/eQnfEy/Configuring.png)

After finishing the preparation of the template (when you get something similar to the template spreadsheet), just click on the extension icon in the top right-side and the tool will be automatically configured to start marking.

# Marking exams
Open a student's exam on the web and click on the extension button. The evidencing mode will be activated in the sidebar. Clicking on the switch in the sidebar, you can change from evidencing mode to marking mode.

## Finding evidences
Starting in finding evidences mode, the teacher must highlight the evidences to set later on the mark for the students' exams.
To annotate, just underline the text that you will use as evidence for further marking and the sidebar will be opened automatically to choose which one is the competence for the exam you are highlighting at.
![Evidencing mode screenshot](https://image.ibb.co/jHGerd/Evidencing.png)


## Marking the exam
When moving to the marking exam mode, you can:
- Use the sidebar as an index to go through the different evidences for the competence.
- Mark the current exam just clicking on the buttons in the sidebar.
- The mark is automatically translated to the spreadsheet when clicking on it, avoiding errors or manual copy paste.
![Marking mode screenshot](https://image.ibb.co/gnO3HJ/Marking.png)

# Compatibility
## Compatible repositories for exams
It is possible to annotate any HTML webpage or PDF file saved in .PDF raw format. The PDFs can be hosted in any website which allows a view of the RAW version of the PDF (like [this one](http://www.pdf995.com/samples/pdf.pdf)) or stored in Dropbox (like [this other one](https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?raw=1)).
The student's exam must have an unique URL. The URL is the mechanism to identify the row in the spreadsheet to automatically populate student's exam marks in the spreadsheet while annotating.

## Dropbox PDF

Mark&Go supports PDFs stored in Dropbox. Dropbox, by default, previews PDFs in its own previewer. It is possible to annotate, but its not suitable to work with. For that, Dropbox allow us to view PDFs using the native chrome PDF visor (rendering of the raw version of the PDF) and annotate using the highlighter. To get the raw version of a PDF requires to be publicly shared:

In dropbox, in the file that we want to share, click on "Share" button and click on "Create a link". We don't have to give editing permissions for the file, with reading is enough.

The URL should have more or less this format:

https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?dl=0

We must change link's last parameter from dl=0 to raw=1.The result will be something like this:

https://www.dropbox.com/s/lnek1vbhlmi96kj/Aalst%20-%202014%20-%20Data%20Scientist%20The%20Engineer%20of%20the%20Future.pdf?raw=1

This is the link we must add to the spreadsheet for further classification.