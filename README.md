# Squash / ff-only


Git laboratoriya ishi — merge va rebase usullari.

--squash feature'dagi barcha commitlarni bitta commit qilib qo'shadi. --ff-only faqat fast-forward mumkin bo'lsagina birlashtiradi, aks holda rad etadi.

## Asosiy buyruqlar

```bash
git merge --squash feature && git commit -m "..."
git merge --ff-only hotfix   # OK
git merge --ff-only dev      # fatal: Not possible to fast-forward
```

## Tarix

```
* f5112ff dev: yangi ish
| * 53a25eb hotfix: tuzatish
|/  
* 0721fcf feature (squash): 3 ta commit bittaga birlashtirildi
| * d8e912e feature: qadam 3
| * 0aeeb60 feature: qadam 2
| * 98a9bcf feature: qadam 1
|/  
* 45168b2 Initial commit
```
