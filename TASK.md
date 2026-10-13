Tu es l'exécutant de cette tâche : fais-la toi-même, sans déléguer à un sous-agent ni via ACP.

## Objectif unique

Produire deux modules noyau **cross-compilés** pour la Kobo Mini, à partir des sources 2.6.35.3 :

- `tun.ko` (driver /dev/net/tun)
- `ipv6.ko` (pile IPv6 : `af_inet6.c`, `addrconf.c`, `route.c`, ndisc, …)

avec le vermagic **exactement** égal à :

```
2.6.35.3-850-gbc67621 preempt mod_unload modversions ARMv7
```

Rien d'autre. Ni image noyau, ni bootloader, ni flash.

## Cible mesurée (faits, pas d'hypothèses)

Machine : `ssh root@10.102.31.193` (mot de passe/clé déjà en place, connexion vérifiée le jour de la consigne).

```
$ uname -a
Linux kobo 2.6.35.3-850-gbc67621+ #619 PREEMPT Thu Dec 22 15:29:00 CST 2016 armv7l
$ cat /proc/cpuinfo | head -20
ARMv7 Processor rev 5 (v7l), CPU part 0xc08 (Cortex-A8), Features: vfp vfpv3 neon
Hardware: Freescale MX50 Reference Design Platform
$ zcat /proc/config.gz | grep -E 'CONFIG_(MODULES|MODULE_UNLOAD|MODVERSIONS|KALLSYMS|CPU_V7|AEABI|VFPv3|NEON|PREEMPT|CRC32|NETDEVICES|NET|INET|SYSCTL|XFRM)'
CONFIG_MODULES=y  CONFIG_MODULE_UNLOAD=y  CONFIG_MODVERSIONS=y
CONFIG_KALLSYMS=y CONFIG_CPU_V7=y CONFIG_AEABI=y CONFIG_VFPv3=y
CONFIG_NEON=y CONFIG_PREEMPT=y CONFIG_CRC32=y CONFIG_NETDEVICES=y
CONFIG_NET=y CONFIG_INET=y CONFIG_SYSCTL=y CONFIG_XFRM=y
# CONFIG_IPV6 is not set   # CONFIG_TUN is not set   # CONFIG_NETFILTER is not set
$ strings /drivers/ntx508/wifi/dhd.ko | grep vermagic
vermagic=2.6.35.3-850-gbc67621 preempt mod_unload modversions ARMv7
```

La config complète du noyau en marche et un `.ko` de référence sont déjà dans le dépôt :

- `<racine>/kobo.config` (copie de `/proc/config.gz` décompressé)
- `<racine>/dhd.ko.reference` (un module réellement livré par Kobo, pour comparer)

Vérifications de faisabilité **déjà faites**, ne pas les refaire :

- `net/ipv6/Kconfig` de la 2.6.35 amont : `menuconfig IPV6 / tristate "The IPv6 protocol" / default m` → le module s'appelle `ipv6`.
- `drivers/net/Kconfig` de la 2.6.35 amont : `config TUN / tristate ... select CRC32` → le module s'appelle `tun`, et `CONFIG_CRC32=y` est bien présent sur la cible.
- Un `.ko` est identique que le noyau soit construit `=m` ou `=n` : les charger dans ce noyau `=n` emprunte le code `=m`.

## Espace de travail

`/home/jacques/programmes/liseuse/ygg-kobo/` — dépôt git déjà initialisé (commit de base `de36ba7`).

Arborescence attendue :

```
ygg-kobo/
  kobo.config              (existant)
  dhd.ko.reference         (existant)
  localversion-850-gbc67621   (à créer : fichier contenant cette chaîne)
  src/                     (arbre noyau décompressé, NON suivi par git — .gitignore)
  out/tun.ko               (livrés, suivis par git)
  out/ipv6.ko
  README.md                (commandes exactes + ce qui a marché / échoué)
```

Règles : `src/` doit être ignoré par git (l'arbre pèse ~700 Mo décompressé). Les `.ko` livrés, eux, sont versionnés. **Commits intermédiaires** à chaque jalon (outil en place, compilation réussie, vérifications faites), pas seulement à la fin.

## Ce que tu dois faire, dans l'ordre

1. **Sources** : récupérer un arbre 2.6.35.3 dans `src/`. Deux candidats, teste d'abord le premier :
   - `https://cdn.kernel.org/pub/linux/kernel/v2.6/linux-2.6.35.3.tar.xz` (57 Mo, vanilla) ;
   - `https://github.com/marek-g/kobo-kernel-2.6.35.3-marek` (arbre Kobo MX50 complet, `.config` inclus) en secours si le vanilla pose problème.
   N'importe lequel convient pour `drivers/net/tun.c` et `net/ipv6/*` : ne modifie aucun code source du noyau. Uniquement ajouter un fichier `localversion-850-gbc67621` à la racine de l'arbre pour obtenir le `UTS_RELEASE` voulu.

2. **Config** : partir de `kobo.config` (la vraie config du noyau en marche) placé dans `src/.config`, puis changer exactement deux choses :
   - `# CONFIG_IPV6 is not set` → `CONFIG_IPV6=m`
   - `# CONFIG_TUN is not set` → `CONFIG_TUN=m`
   Ne touche à aucun autre symbole : le vermagic en dépend (`preempt`, `mod_unload`, `modversions`, `ARMv7`, absence de `SMP`). Vérifie que `CONFIG_UNUSED`/`CONFIG_XFRM` ne changent pas de valeur et que tu n'ajoutes aucune option. Si `make oldconfig` veut ajouter des symboles, réponds de façon à ne rien changer d'autre (un simple `sed` puis `make prepare` suffit ; pas besoin d'un `olddefconfig` fidèle).

3. **Outil de compilation ARM**. Essaie dans cet ordre, et **raconte dans README.md ce qui a échoué et pourquoi** :
   - a. Celui déjà présent : `~/programmes/liseuse/koxtoolchain/x-tools/arm-kobo-linux-gnueabihf/bin/arm-kobo-linux-gnueabihf-gcc` (GCC 14.4.0). GCC 15 hôte vs 14 cross : pour de la 2.6.35 il faudra très probablement `-std=gnu89 -Wno-implicit-function-declaration -Wno-int-conversion -fcommon`. Fais un essai réel sur `M=drivers/net modules`.
   - b. Si (a) échoue : image Docker. Des images locales existent (`docker images` : `debian:trixie`, `debian:latest`, `lunatik-deb-builder:trixie`) mais elles sont de Debian moderne (pas de GCC 4.x). Tire alors `debian:jessie` ou `debian:wheezy` du hub (leurs dépôts sont sur `archive.debian.org`) et installe la chaîne croisée, p. ex. `gcc-4.9-arm-linux-gnueabihf` (jessie) ou `gcc-4.6-arm-linux-gnueabi` (wheezy). Monte `src/` dans le conteneur, n'y installe rien de persistant.
   - c. Dernier recours si Docker échoue : chaîne `arm-2010.09` de Freescale/Sourcery CodeBench (celle qui a construit ce noyau : `gcc 4.4.4 (4.4.4_09.06.2010)`).
   
   Contrainte : la CRC de `modversions` ne dépend pas du compilateur (genksyms calcule sur les prototypes), donc un GCC 4.x différent de celui de Kobo est acceptable — mais ne le remplace pas par un GCC moderne en gardant une sortie douteuse : si tu utilises modernes GCC + drapeaux de compatibilité, dis-le explicitement dans le rapport, c'est un fait important pour la suite.

4. **Compiler les modules** (ne jamais lancer `make Image`/`uImage`/`bzImage`, ne rien flasher) :
   - host GCC moderne autorisé pour les outils (`scripts/` : modpost, fixdep) ;
   - `make modules_prepare` puis `make M=drivers/net modules` pour `tun.ko`, `make M=net/ipv6 modules` pour `ipv6.ko` ;
   - `KERNELVERSION`/`UTS_RELEASE` doit valoir `2.6.35.3-850-gbc67621` — **vérifie-le dans la sortie de modpost** (`MODPOST 1 modules` + le chemin de sortie) et surtout via `modinfo`/`modinfo.sh`.

5. **Vérifications obligatoires** (à exécuter, pas à supposer) :
   - `modinfo -F vermagic` des deux `.ko` **strictement égal** à la chaîne ci-dessus ; compare aussi avec `dhd.ko.reference` (`modinfo -F vermagic dhd.ko.reference`).
   - `readelf -h` : `Machine: ARM`, `Flags: EABI5`, `Tag_CPU_arch: v7`, `Tag_FPU: VFPv3 (pas de VFPv4)` — la cible est un Cortex-A8, pas un Cortex-A15.
   - `readelf -s out/*.ko | grep -w 'UND'` : les symboles importés doivent tous exister côté noyau (tu peux comparer la liste aux `__ksymtab_*` de `cat /proc/kallsyms` sur la Kobo — les `__crc_*` ne sont **pas** exposés, donc **n'essaie pas** de comparer les CRC toi-même : c'est `insmod` qui fait ce contrôle, et un écart échoue proprement en `-ENOEXEC` sans planter).
   - Compile réellement : une erreur ne se lit pas, elle se compile.

6. **Livrer** dans `out/` : `tun.ko` et `ipv6.ko`, plus un `README.md` listant l'outil exact utilisé, les commandes exactes, la vermagic, et si un drapeau de compatibilité type `-fcommon`/`-Wno-implicit-function-declaration` a été nécessaire.

## Interdictions

- **Aucun `insmod`/`modprobe` sur la Kobo**, aucune écriture sur la machine distante, aucun `mknod`, aucun test réseau. Uniquement du SSH en lecture si besoin.
- Ne touche pas au dépôt `~/programmes/liseuse/koreader` (il doit rester propre).
- Ne touche pas à `/etc/nixos`, ne lance aucun `nix build`, ne lance aucun `nix flake update`.
- Ne modifie aucun fichier source du noyau : uniquement `localversion-850-gbc67621` et la config.
- N'ouvre pas le sujet `yggdrasil-ng`, `dhtdns`, ni le plugin KOReader : cette tâche s'arrête aux deux `.ko`.

## Rapport final attendu

Distinguer nettement :
1. ce qui est fait et prouvé (commandes + sorties réelles),
2. ce qui n'est pas fait, avec la raison,
3. le fait déterminant pour la suite : le vermagic obtenu, la présence éventuelle de drapeaux de compatibilité, et si les deux modules importent des symboles absents du noyau (liste-les).

Si tu butes : dis-le explicitement au lieu de bricoler une solution inventée. N'écris aucune règle sans preuve dans le dépôt.

