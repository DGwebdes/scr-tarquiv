# Tarquiv 

Archive files with more ease. Simple wrap around tar.

Tarquiv is a bash script to simplify archiving logs and other important directories.

## How to use

Use tarquiv to quickly create .tar.gz archive files. Pass it the name of the target and a name.

Clone the source repo:
```bash
git clone https://github.com/DGwebdes/scr-tarquiv.git
```

Run it:
```bash
./tarquiv <target-directory> [name]
```

Name is optional, if no name is provided tarquiv preppends "tarquiv_"

Tarquiv will output an archive file in the format:

```<name>-date_hour``` if name is provided, or
```tarquiv_date_hour``` if no name is provided

Example:

```tarquiv /home/username``` will output:
```tarquiv_2026-12-25_122100```

```tarquiv /var/log myLogs``` will output:
```myLogs-2026-12-25_122500```

The archive file is saved in the current working directory.

Tarquiv will only archive directories.

---

_Inpired_by_:
[Roadmap.sh](https://roadmap.sh/projects/log-archive-tool)


