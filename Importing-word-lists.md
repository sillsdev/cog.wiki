Cog supports importing two different word list formats: WordSurv 6 XML and tab-delimited text.

## Import word lists from WordSurv 6

To import word list data from a WordSurv 6 database, follow these steps:

1. Open the database in WordSurv.
2. On the **File** menu, click **Export/Survey/To XML File**.
3. Choose the survey that you wish to export by selecting it in the **Name** drop-down box, then click **Export**.
4. Take note of where you save the XML file so that you can find it when you import it to Cog.
5. Open Cog.
6. On the **File** menu, click **New** to create a new project if you have another project open.
7. On the **File** menu, click **Import Word Lists...**.
8. Select **WordSurv XML** in the file type drop-down box at the bottom right of the dialog.
9. Navigate to the directory where you saved the XML file, select it, then click **Open**.

## Import word lists from Excel

Word lists stored in an Excel spreadsheet must first be saved as a tab-delimited text file before it can be imported into Cog. The word lists must organized in a certain way before saving them to a text file. The columns must be word glosses and the rows must be language varieties. The first row contains the actual gloss names. The second column contains the categories (part-of-speech) for each gloss. The categories are optional. If you do not wish to include them, then just leave the second column blank. The first column contains the language variety names. Here is an example:

<table>
  <tr>
    <td></td>
    <td>gloss1</td>
    <td>gloss2</td>
    <td>gloss3</td>
  </tr>
  <tr>
    <td></td>
    <td>cat1</td>
    <td>cat2</td>
    <td>cat3</td>
  </tr>
  <tr>
    <td>variety1</td>
    <td>word1</td>
    <td>word2</td>
    <td>word3</td>
  </tr>
  <tr>
    <td>variety2</td>
    <td>word4</td>
    <td>word5</td>
    <td>word6</td>
  </tr>
  <tr>
    <td>variety3</td>
    <td>word7</td>
    <td>word8</td>
    <td>word9</td>
  </tr>
</table>

Once you have your word lists organized like this in a sheet, it is ready to be imported into Cog. Follow these steps:

1. In Excel, save the word lists sheet as **Unicode Text**. Excel might ask you if you really wish to keep the workbook in this format since it does not support certain features, just click **Yes**.
2. Take note of where you save the text file so that you can find it when you import it to Cog.
3. Open Cog.
4. On the **File** menu, click **New** to create a new project if you have another project open.
5. On the **File** menu, click **Import Word Lists...**.
6. Select **Tab-delimited Text** in the file type drop-down box at the bottom right of the dialog.
7. Navigate to the directory where you saved the text file, select it, then click **Open**.