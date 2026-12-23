# VitaPorts

Search a port, connect a Vita over USB (VitaShell USB mode), and the site copies the
port's plugins and the visitor's own game files to the right place. The VPK comes from
the port's official GitHub or VitaDB page and is installed in VitaShell.

Works in Chrome or Edge on a computer. No game files are hosted or uploaded.

## Put it online (free)
1. Make a GitHub repo and upload this folder's contents.
2. Settings > Pages > Deploy from branch > main / root.
3. Your site is at https://<you>.github.io/<repo>/

You can also double-click index.html to use it on your own PC.

## Add a port
Edit the CATALOG list near the top of the script in index.html. Example:

  {name:"Crazy Taxi", port:"Crazy Taxi Vita", author:"TheFloW", stage:"Release",
   page:"https://...", plugins:["kubridge","fd_fix"], shacccg:true,
   data:{dest:"crazytaxi", items:[
     {kind:"file", name:"Game .obb", saveAs:"main.obb", accept:".obb", hint:"..."},
     {kind:"folder", name:"Data", hint:"..."}]}}

- plugins: "kubridge" and/or "fd_fix" (copied to ux0:tai and added under *KERNEL)
- data.dest: folder under ux0:data/
- items: what the visitor supplies. "folder" copies the whole folder; saveAs renames a file.

## List every port from your tracker sheet
In Google Sheets: File > Share > Publish to web > choose the Port Tracker tab > CSV.
Paste that link into SHEET_CSV_URL at the top of the script. Every row with a
"GitHub / Developer Page" link shows up in the search. Rows whose Game Name matches a
CATALOG entry get its copy recipe.
