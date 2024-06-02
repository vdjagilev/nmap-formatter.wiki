This page contains screenshots and examples of output

## HTML

### Dark mode (+ floating table of contents)

Command used:

```bash
nmap-formatter html example.xml --html-toc-float=true > example.html
```

Screenshot:

![nmap-example-html](https://user-images.githubusercontent.com/2762286/166215713-02ab3e43-5e89-4f4a-b9f1-64651f2939e1.png)

### Light mode

Command used:

```bash
nmap-formatter html example.xml --html-dark-mode=false > example-light.html
```

Screenshot:

![nmap-example-light-html](https://user-images.githubusercontent.com/2762286/166215914-218b9b6e-7ad6-41c8-8552-2a6cac0c0f4f.png)

## Markdown

Command used:

```bash
nmap-formatter md example.xml > example.md
```

Screenshot (VSCode markdown preview):

![nmap-example-md](https://user-images.githubusercontent.com/2762286/166216190-1bdf3b45-e0bc-4bba-80ae-eefabb38cf6a.png)

## CSV

Command:

```bash
nmap-formatter csv example.xml > example.csv
```

Screenshot (LibreOffice Calc):

![nmap-example-csv](https://user-images.githubusercontent.com/2762286/166216517-8f1bf534-d39f-4a2c-a371-844ef314dd48.png)

## JSON

Command:

```bash
cat example.json | nmap-formatter json | jq
```

Screenshot:

![nmap-example-json](https://user-images.githubusercontent.com/2762286/166216955-a395961e-1811-44f8-9554-3447fc560103.png)

## Graphviz (dot)

Command:

```bash
cat example.xml | nmap-formatter dot | dot -Tsvg > test.svg
```

Screenshot of the SVG file opened in the browser:

![nmap-example-dot](https://user-images.githubusercontent.com/2762286/180618635-f5f7f248-789b-467a-ace8-907afed6e1cc.png)

## SQLite

The `example` file here is radialnet.xml taken from here: https://github.com/nmap/nmap/blob/master/zenmap/radialnet/share/sample/nmap_example.xml

Command:

```bash
cat example.xml | nmap-formatter sqlite
```

Open `nmap.sqlite` file.

A unique scan with joined IP/hostname addresses (`nf_` prefix in database tables are nmap-formatter specific columns)
![image](https://github.com/vdjagilev/nmap-formatter/assets/2762286/05d390d0-8686-4db4-ac17-672ff9bb708d)

A case with ports:

![image](https://github.com/vdjagilev/nmap-formatter/assets/2762286/35b4e0f8-b363-41e1-a98d-6e4c72306c68)

SQLite database allows to query all kinds of data very flexibly and SQLite format is easily transferrable.

## Excel

Excel output looks like this:

```bash
cat example.xml | nmap-formatter excel > example.xlsx
```

![example](https://github.com/vdjagilev/nmap-formatter/assets/2762286/90f184e5-53cd-4da8-a98c-cd05dbf2e496)

## D2 lang

The D2 lang (https://d2lang.com/tour/intro) is very flexible diagram scripting language that can help you to build quite nice graphs.

Notice: It's faster to generate SVG instead

```bash
cat example.xml | nmap-formatter d2 | d2 --theme 200 --layout elk example.png
```

![example.png](https://github.com/vdjagilev/nmap-formatter/assets/2762286/2350e34b-c545-4e17-b283-83248d8163b3)
