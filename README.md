# wiki

The home of the mootsmiths wiki. The pages are in this repository's GitHub wiki, not in its code.

Status on 2026-12-29: the repository exists and is private. The wiki is not on yet. GitHub gives a wiki to a repository of a free organization only when the repository is public. This was tested on 2026-12-29: a request to turn the wiki on for this private repository left it off.

## To turn the wiki on

Stephen decides when this repository goes public. A public repository makes each wiki page readable by anyone.

1. Make the repository public: Settings, General, Danger Zone, Change visibility.
2. Turn the wiki on: Settings, General, Features, Wikis. Tick "Restrict editing to collaborators only" to limit who can write.
3. Open the Wiki tab and make the first page in the browser. GitHub does not make the wiki's git repository until the first page exists.

## How the wiki is stored

The wiki is a second git repository beside this one:

    https://github.com/mootsmiths/wiki.wiki.git

- Each page is a Markdown file. `Home.md` is the front page.
- Each edit is a commit, made in the browser or pushed from a clone.
- It has no pull requests and shows one branch.

When the wiki is on, clone it to `ms/wiki.wiki/` in the yard.
