<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="branding/hero.png">
  <img src="branding/hero.webp" alt="Cinetic. Motion design your agent can cut." width="100%">
</picture></p>

### Give your coding agent a brief. Get back a film, and the code to change it.

<a href="https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4"><img src="https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.gif" alt="Cinetic v3 launch film, by Leon Lin" width="100%"></a>

Launch film by Leon Lin. [Watch it with sound](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4) or read [the credits](https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.credits.md).

<br>

## From brief to export

1. You write the brief.
2. The agent writes the script and makes the artwork.
3. It animates each scene and cuts the film to music.
4. It checks the export and fixes what is wrong.
5. You get a 1080p film at 60 fps and its source code.

There are two skills. **cinetic-studio** is the current one, with written direction and Python tools. **cinetic** is the earlier kit, built on Remotion, with 192 parts:

<img src="branding/tally.svg" alt="192 parts in the Remotion kit. Type 43, interface 35, objects 26, transitions 23, effects 21, designs 14, grounds 12, camera 11, hosts 7." width="100%">

<br>

## Install

```sh
npx skills add loganknox/cinetic --skill cinetic-studio
```

Inside Claude Code:

```text
/plugin marketplace add loganknox/cinetic
/plugin install cinetic@cinetic
```

Rendering on your machine needs Python 3.10 or later and FFmpeg. The Remotion kit needs Node 22 or later.

<br>

## Good to know

- A film takes your agent more time and tokens than a normal task.
- Remotion is free for individuals and for companies of up to three people. Larger companies need its paid licence.
- Music, footage and logos keep their own terms. Check them before you publish.

<br>

## Licence and credits

[MIT](LICENSE), copyright 2026 Leonxlnx. Logos in the kit belong to [their owners](skills/cinetic/kit/public/logos/CREDITS.md).

Logan Knox edition, 25 December 2026: new covers, graphics and README, without the original automation files. Based on [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) by Leon Lin, who wrote the software.

<br>

<a href="https://github.com/loganknox"><picture><source media="(prefers-reduced-motion: reduce)" srcset="branding/sign-still.svg"><img src="branding/sign.svg" alt="Logan Knox" width="100%"></picture></a>
