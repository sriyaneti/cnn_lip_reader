# Data

The datasets are too large for GitHub (~13 GB), so they are **not tracked in git**.

## Download

All data is stored in Google Drive:

**https://drive.google.com/drive/u/1/folders/1cRzLgwGgyACrh4kIIdIDPJ0KgQzP5aIQ**

Download the folder contents and place them in this `data/` directory so the layout matches below.

## Expected layout

```
data/
├── README.md
├── WildVSR/              # ~98 MB
│   ├── labels.json
│   └── videos/           # 0000.mp4, 0001.mp4, ...
└── ds1/                  # ~13 GB
    ├── s1/               # speaker folders s1 … s34
    │   ├── bbaf2n.mpg
    │   └── ...
    └── ...
```

Everything in `data/` except this README is gitignored.
