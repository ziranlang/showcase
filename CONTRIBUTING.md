# Add your app

1. Fork the [GitHub repository](https://github.com/ziranlang/showcase/fork) and create a branch.
2. Upload a WebP preview to `images/`. Use a lowercase filename such as `my-app.webp`. Use a 1040 × 650 screenshot or a square 384 × 384 app icon. Keep the file under 1 MB and remove private information.
3. Append an object to [apps.json](apps.json). Use the filename without `.webp` as your unique `id`. Put a comma between entries.

```json
{
  "id": "shovey",
  "name": "Shovey",
  "publisher": "Waozi",
  "description": "Solve tile puzzles and build your own levels.",
  "url": "https://shovey.xyz/",
  "preview": "screenshot",
  "color": "sand"
}
```

4. Choose `screenshot` or `icon` for the preview and `sand`, `mint`, `sky`, `peach` or `lilac` for its background. Link to a public HTTPS page where someone can use, download or inspect the app.
5. [Open a pull request](https://github.com/ziranlang/showcase/compare) against `master`. Mention how your app uses Ziran and confirm you can share the image. You can also [contribute on Gitea](https://git.waozi.xyz/ziran/showcase/pulls).

The gallery picks up merged entries automatically. To update an existing app, keep its `id` and edit the same entry.
