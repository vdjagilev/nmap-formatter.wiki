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
