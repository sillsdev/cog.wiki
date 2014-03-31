All word lists must first be transcribed into the International Phonetic Alphabet (IPA). Once you have transcribed all of your word lists, you can create a new Cog project. When you first open Cog, it will automatically create a new project. You can manually create a new project by clicking on the **File** menu, then clicking **New**. Cog will start in the **Word lists** view of the **Input** area. You will notice a list of tasks that you can perform in the sidebar on the left.

## Manually entering word lists
If you have not entered your word lists into another application, you can manually enter word lists. You must first add all meanings and language varieties. To add a variety, click on **Add a new variety** in the tasks sidebar. For a language variety, you only have to specify a name. To add a meaning, click on **Add a new meaning** in the tasks sidebar. For a meaning, you must specify a gloss. You can optionally specify a category/part-of-speech. This is useful for stemming, and will be discussed later. You can edit, remove, and review all meanings in the **Meanings** view. Once you have added all of the language varieties and meanings, you can enter transcribed word forms into the word lists table. You can edit a cell in the table, by clicking on it twice. If a variety has multiple word forms for a single meaning, you can enter them all in the same cell by separating them with a comma (,).

## Importing word lists
If you have already captured the word lists in another software program, such as WordSurv or Excel, you can import the existing data into Cog.

### Importing from WordSurv 6
To import word lists from a WordSurv 6 database, follow these steps:

1. Open the database in WordSurv 6.
2. On the **File** menu, click **Export/Survey/To XML File**.
3. Choose the survey that you wish to export by selecting it in the **Name** drop-down box, then click **Export**.
4. Take note of where you save the XML file so that you can find it when you import it to Cog.
5. Open a new project in Cog.
7. On the **Word lists** view, click **Import word lists** in the tasks sidebar.
8. Select **WordSurv 6 XML** in the file type drop-down box at the bottom right of the dialog.
9. Navigate to the directory where you saved the XML file, select it, then click **Open**.

### Importing from WordSurv 7
To import word lists from a WordSurv 7 database, follow these steps:

1. Open the database in WordSurv 7.
2. On the **File** menu, click **Export/Survey/CSV**.
3. Take note of where you save the CSV file so that you can find it when you import it to Cog.
4. Open a new project in Cog.
5. On the **Word lists** view, click **Import word lists** in the tasks sidebar.
6. Select **WordSurv 7 CSV** in the file type drop-down box at the bottom right of the dialog.
7. Navigate to the directory where you saved the CSV file, select it, then click **Open**.

### Importing from Excel
Word lists stored in an Excel spreadsheet must first be saved as a tab-delimited or comma-delimited text file before it can be imported into Cog. The word lists must organized in one of two ways before saving them to a text file. You can either organize your word lists with glosses as columns and varieties as rows, or the opposite, with word varieties as columns and glosses as rows. The first row and column are headers and should contain the glosses and variety names. You can include categories (parts-of-speech) as well. The categories would be on the second row if each column represents a gloss, or on the second column if each row represents a gloss. If you do not wish to include them, then just do not include that row or column. Here is an example where columns represent glosses and rows represent varieties and categories are included:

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
3. Open a new project in Cog.
4. On the **Word lists** view, click **Import word lists** in the tasks sidebar.
5. Select **Tab-delimited Text** in the file type drop-down box at the bottom right of the dialog.
6. Navigate to the directory where you saved the text file, select it, then click **Open**.
7. In the **Text Import** dialog, select the correct format of your word lists and whether your word lists includes categories, then click **Import**.