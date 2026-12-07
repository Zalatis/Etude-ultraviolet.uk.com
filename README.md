# Solution
Utilisateur : cleo@ultraviolet.uk.com
Mot de passe : Lahontedelafamille1!

## Se marquer en tant que membre

```js
function member() {
  document.querySelectorAll('.i5U4Sq_guestOnly').forEach(el => el.remove());
  document.querySelectorAll('.i5U4Sq_memberOnly').forEach(el => el.classList.remove('i5U4Sq_memberOnly'));
  document.querySelectorAll('.i5U4Sq_memberOnly').forEach(el => el.classList.remove('i5U4Sq_memberOnly'));
  document.querySelectorAll('.toIONW_uvOnly').forEach(el => el.classList.remove('toIONW_uvOnly'));
}

member();

new MutationObserver(nettoyer).observe(document.documentElement, {
  childList: true,
  subtree: true,
  attributes: true,
  attributeFilter: ['class']
});
```

## Afficher les combats

```js
document.cookie = "uv_member=1; path=/";
localStorage.setItem("uv-basement", "1");
localStorage.setItem("uv-mode", "fight");
location.reload();
```

## Cacher les combats

```js
document.cookie = "uv_member=; path=/; max-age=0";
localStorage.removeItem("uv-basement");
localStorage.removeItem("uv-mode");
location.reload();
```
