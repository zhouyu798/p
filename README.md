# p

Experimental portfolio site for validating opening scroll animations and page motion.
The production site repository `zhouyu798.github.io` must not be used as this project's remote.

Public URL:

```text
https://zhouyu798.github.io/p/
```

## Local Commands

```bash
npm install
npm run dev
npm run build
npm run preview
```

## GitHub Pages

1. Create an empty GitHub repository named `p`.
2. Bind this project to the new repository:

   ```bash
   git remote set-url origin https://github.com/zhouyu798/p.git
   git branch -M main
   git push -u origin main
   ```

3. In GitHub, open `Settings > Pages`.
4. Set `Build and deployment` to `GitHub Actions`.
5. Pushes to `main` will build and publish `dist` through `.github/workflows/deploy.yml`.

## Deployment Notes

- Vite `base` must stay `/p/`.
- React Router reads `basename` from `import.meta.env.BASE_URL`.
- Public assets should continue to use `assetPath()` so deployed paths resolve under `/p/`.
- Do not commit machine-local absolute paths or development-only URLs.

## Recovery

View commits:

```bash
git log --oneline
```

Revert a motion change:

```bash
git revert <commit>
git push
```

To remove this short-path experiment, disable Pages or delete the `p` repository on GitHub.
To disconnect the local remote:

```bash
git remote remove origin
```

## Migrating Back To The Main Site

If the experiment is approved, clone `zhouyu798.github.io` separately, create a branch, copy the verified code and assets, change Vite `base` back to `/`, build-test, then publish through an explicit merge commit.
