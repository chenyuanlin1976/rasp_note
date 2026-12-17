# Tagging a release in a repo workspace (RK3566, Android 14)

A release of a `repo` tree is reproducible only if you record the exact commit of **every** project.
Do three things when you finalize an image:

+ save a **pinned manifest** (`repo manifest -r`): this is the source of truth;
+ optionally put the same **Git tag** in every project, so people can find the release with plain Git;
+ write the release name **into the image** and into the archive folder, so you can tell which release a device runs.

How `repo`, manifests and `repo forall` work: [Googles_Repo.md](Googles_Repo.md).

## 1. Tag naming

Use a name that includes the board, the Android version, the release version and the date:

```text
rk3566-a14-v1.0.0-20261218
```

Avoid bare names like `v1.0` or `release`. When one workspace builds several boards or branches, they collide.

A tag marks **source**, and the build variant (`user`, `userdebug`) is a build option.
If you build several variants from the same source, keep one tag and put the variant into the image folder name
(for example `rk3566-a14-v1.0.0-20261218-user/`). Don't make a second tag such as `...-rel` / `...-dbg` that points to the same commits.

## 2. Pin the manifest and tag the projects

Run these commands at the workspace root, with the tree checked out at the revisions you built.
Run `repo status` first: uncommitted changes are not in the commits you tag.

```shell
export TAG=rk3566-a14-v1.0.0-20261218

# 1. Pinned manifest: every <project> gets revision="<commit SHA>"
repo manifest -r -o "$TAG.xml"

# 2. Annotated tag in every project (at its current HEAD)
repo forall -c 'git tag -a "$TAG" -m "RK3566 Android 14 release v1.0.0 (2026-12-18)"'

# 3. Push the tags; $REPO_REMOTE is the project's remote name from the manifest (often not "origin")
repo forall -c 'git push "$REPO_REMOTE" "refs/tags/$TAG"'

# 4. Check: print the projects that don't have the tag
repo forall -c 'git rev-parse -q --verify "refs/tags/$TAG" >/dev/null || echo "missing: $REPO_PATH"'
```

`repo forall` runs the command in each project with the environment of the calling shell, so the exported `$TAG` is visible there.
It also sets `$REPO_PROJECT`, `$REPO_PATH` and `$REPO_REMOTE` for each project.

You can push tags only to servers you control (your company Gerrit or GitLab mirror).
For projects that come straight from Google or Rockchip servers, or for read-only prebuilt vendor drops, the push fails.
Those projects are still pinned in the manifest from step 1, so the manifest stays the source of truth.

Open `$TAG.xml` and check that each `<project>` has a `revision` with a full commit SHA.

## 3. Store the manifest where others can use it

Commit the pinned manifest to your manifest repository (for example `releases/$TAG.xml`) and push it.
Anyone can then rebuild the release:

```shell
repo init -u <manifest-url> -b <manifest-branch> -m releases/rk3566-a14-v1.0.0-20261218.xml
repo sync -c -j8
```

If you have only the XML file, copy it into `.repo/manifests/` and use `repo init -m <file>.xml`.

## 4. Put the release name into the image and the archive

A Git tag doesn't tell you which release is running on a flashed board. Record it in the build output too.

+ **Archive folder:** keep everything for one release together, for example `releases/rk3566-a14-v1.0.0-20261218-user/`.
  Put in it `update.img` (or the `rockdev/` images), SHA-256 checksums, the build log and the pinned manifest.

  ```shell
  sha256sum update.img > update.img.sha256
  ```

+ **Device properties:** `BUILD_NUMBER` set in the environment before the build goes into `ro.build.version.incremental`
  and the build fingerprint. For your own release string, define a vendor property such as
  `ro.vendor.<company>.image_version` in `PRODUCT_VENDOR_PROPERTIES` (see [../AOSP_cfg/system_properties.md](../AOSP_cfg/system_properties.md)).
  Rockchip SDK build scripts may set their own version values; check `build.sh` in your SDK.
+ **Check on the device:**

  ```shell
  adb shell getprop ro.build.display.id
  adb shell getprop ro.build.version.incremental
  adb shell getprop ro.vendor.<company>.image_version
  adb shell cat /proc/version          # kernel version and build time
  ```

## Related notes

+ [Googles_Repo.md](Googles_Repo.md), [AOSP_build.md](AOSP_build.md)
+ [../AOSP_cfg/system_properties.md](../AOSP_cfg/system_properties.md), [../AOSP_cfg/rk3566_ota_partitions.md](../AOSP_cfg/rk3566_ota_partitions.md)
+ [../../DevTools/git_cmds.md](../../DevTools/git_cmds.md)

## Reference

+ [Repo command reference (AOSP)](https://source.android.com/docs/setup/reference/repo)
+ [Manifest format (git-repo)](https://gerrit.googlesource.com/git-repo/+/HEAD/docs/manifest-format.md)
+ [git-tag documentation](https://git-scm.com/docs/git-tag)
