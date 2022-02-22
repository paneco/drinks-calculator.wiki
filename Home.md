Welcome to the drinks-calculator wiki!

## Steps to Checkout code:
From your terminal do the following:
```
git fetch --all --prune
git pull --rebase
```

## Steps to Update dependencies:
From your terminal do the following:
1. Upgrade NPM if necessary
```
npm install -g npm@latest
```
2. Fix any security issues if necessary
```
npm audit fix
```
3. Find any obsolete dependencies:
```
npm outdated
```
4. Update dependencies
```
npm update
```