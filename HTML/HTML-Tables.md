### HTML Table - HTML tables are used to display structured data in rows and columns.

 ## Example - 

- Employee records
- Student marks
- Product lists
- Order details
- Reports and dashboards

 ### Important HTML Table Tags

| Tag | Purpose |
| --- | --- |
| `<table>` | Defines a table |
| `<tr>` | Defines a table row |
| `<th>` | Defines a header cell |
| `<td>` | Defines a data cell |
| `<thead>` | Groups header rows |
| `<tbody>` | Groups body rows |
| `<tfoot>` | Groups footer rows |
| `<caption>` | Defines the table title |
| `<colgroup>` | Groups columns for styling |
| `<col>` | Specifies properties for a column |

  
  ### Basic Table Structure

```html
  <!DOCTYPE html>
   <html>
        <body>
            <table class="employee-table" border="1" cellpadding="15">
             <caption>Employee Information</caption>
              <colgroup>
                    <col style="background-color: lightblue;"> ## targets the first column.
                    <col style="background-color: lightyellow;"> ## targets the second column.
                </colgroup>
                <tr>
                    <th>ID</th>
                    <th>Name</th>
                    <th>Role</th>
                </tr>
                <tr>
                    <td>101</td>
                    <td>Amit</td>
                    <td>Frontend Developer</td>
                </tr>
                <tr>
                    <td>102</td>
                    <td>Rahul</td>
                    <td>Backend Developer</td>
                </tr>
            </table>
        </body>
    </html>
```
    
```html
  <style>
    .employee-table {
        width: 100%;
        border-collapse: collapse;
    }

    .employee-table th,
    .employee-table td {
        border: 1px solid #ddd;
        padding: 12px;
        text-align: left;
    }

    .employee-table th {
        background-color: #eee;
    }

    .employee-table tbody tr:hover {
        background-color: #f5f5f5;
    }
  </style>
```


 ## Understanding `<th>` vs `<td>`
    
  # `<th>` – Table Header
    
    - Defines a heading cell.
    - Text is bold and centered by default.
    - Provides semantic information about the column or row.
   
  # `<td>` – Table Data

    - Defines a normal data cell.
    - Contains actual table information.
    - Text is left-aligned by default.

 ## Understanding `<thead>`, `<tbody>` and `<tfoot>` --> These tags organize the table into meaningful sections.
 
 1. Rowspan --> These attributes are used to merge table cells. (Merges multiple rows into single celss)
            ex - `<th rowspan='2'></th>`
 
 2. colspan --> colspan merges multiple columns horizontally.
            ex- `<th colspan='2'></th>` ## header occupies two columns.
 
 3. Rowspan --> rowspan merges multiple rows vertically.
            ex - `<th rowspan="2">Frontend</th>` ## first cell occupies two rows.

       ## Difference between Rowspan and Colspan

| Attribute | Direction | Purpose |
| --- | --- | --- |
| rowspan | Vertical | Merges rows |
| colspan | Horizontal | Merges columns |
 
 
 4. Caption Tag – <caption> ---> Used to provide a title or description for a table.
             ex-  `<caption>Employee Information</caption>`

    
 5. Colgroup and Col Tags ---> Used to apply styling or properties to specific columns.
             ex -
             ```html
                <colgroup>
                    <col style="background-color: lightblue;"> ## targets the first column.
                    <col style="background-color: lightyellow;"> ## targets the second column.
                </colgroup>
             ```


 6. Cellpadding ---> cellpadding defines the space between the cell content and its border.(inner spacing)

 7. Cellspacing ---> cellspacing defines the space between adjacent table cells.(Adds space between cells)

    ## Difference Between Cellpadding and Cellspacing

| Feature | Cellpadding | Cellspacing |
| --- | --- | --- |
| Purpose | Space inside cell | Space between cells |
| Position | Inner spacing | Outer spacing |
| Affects | Cell content and border | Adjacent cells |
| HTML5 support | Not supported | Not supported |

    Note:- Both cellpadding and cellspacing are obsolete in HTML5. Use CSS instead.

```html
 <style>
    table {
        border-collapse: collapse; ## To remove the gaps between cells:
    }
        table th,
    table td {
        padding: 15px;  ## cellpadding
    }

    table {
        border-spacing: 10px; ## cellspacing
    }
 </style>
```

 ## How do you make an HTML table accessible? 
    
   - Use `<caption>` to describe the table.
   - Use `<th>` for header cells.
   - Use `scope="col"` for column headers.
   - Use `scope="row"` for row headers.
   - Associate complex headers appropriately.

   ex:
```html
  <table>
    <thead>
      <tr>
       <th scope="col">Name</th>
       <th scope="col">Role</th>
       </tr>
    </thead>
   <tbody>
       <tr>
       <td>Amit</td>
       <td>Frontend Developer</td>
      </tr>
   </tbody>
</table>
```