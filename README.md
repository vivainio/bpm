# bpm

Bloody Project Manager: a macOS GUI take on the `dirs` view of
[ppm](https://github.com/vivainio/personal-project-manager), written in
[Blood](https://github.com/anomalyco/blood). An early first version.

It lists your [zoxide](https://github.com/ajeetdsouza/zoxide) directories and ppm pins and visits,
filters them as you type, and shows the selected repository's branches and changed files.
It only reads that data.

## Run

Needs macOS on Apple Silicon, the Xcode Command Line Tools and
[Blood](https://github.com/anomalyco/blood#get-started) 0.0.28.

```sh
blood test
blood run
```

## License

[MIT](LICENSE). The directory ranking is adapted from zoxide, also MIT; see [LICENSE-zoxide](LICENSE-zoxide).
