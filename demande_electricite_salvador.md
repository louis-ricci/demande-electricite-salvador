# Demande d'électricité au Salvador : stationnarité et ruptures structurelles

*Louis Ricci, février 2026. Rapport généré à partir de [`demande_electricite_salvador.Rmd`](demande_electricite_salvador.Rmd) ; les sorties détaillées des tests sont résumées dans le texte.*


## Introduction

***

<img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/sv.svg" width="150px" align="right" style="margin-left: 20px;">

J'ai choisi d'étudier le Salvador, un pays qui a connu de profonds changements depuis la fin des années 2010 : amélioration de la sécurité, reprise de l'activité après la crise du COVID-19 et adoption du Bitcoin comme monnaie légale en 2021. Dans ce contexte, la **demande d'électricité** est un indicateur avancé de l'activité : elle reflète le dynamisme industriel et l'évolution du niveau de vie de la population. Le Salvador produit une part importante de son électricité à partir de la géothermie (vapeur volcanique), une source stable et bon marché, et participe au Marché Électrique Régional d'Amérique centrale. Étudier la stationnarité de cette série et ses ruptures structurelles permet de savoir si les chocs observés ont un effet durable (racine unitaire) ou transitoire.

**Données :** demande mensuelle d'électricité (TWh) de janvier 2019 à décembre 2024, issue de la base mensuelle mondiale d'[Ember](https://ember-energy.org/data/monthly-electricity-data/).

**Méthode :** désaisonnalisation, puis tests de racine unitaire de Dickey-Fuller (DF, ADF), Zivot-Andrews (une rupture) et Lee-Strazicich (une et deux ruptures).

<br clear="right"/>

***

## 1- Analyse exploratoire et traitement de la série 

Dans cette partie nous allons chercher à comprendre comment s'est comporté la demande d'électricité au Salvador entre 2019 et 2024. Nous analyserons la saisonnalité, si elle existe, et utiliserons différents graphiques pour étayer nos propos.

### 1.1- Évolution de la demande d'électricité au Salvador 

![](figures/evolution_demande.png)

On constate une tendance croissante de la demande d'électricité du Salvador entre 2019 et 2024 avec une évolution sans croissance ni décroissance entre la période 2019-2021, qui fluctue autour de 0,45 TWh par mois, puis une explosion entre fin 2021 et début 2022 qui a bondi de 0,45 à 0,65 TWh par mois trouvant plusieurs causes. Ce "boom" s'explique par la relance industrielle post-COVID plus forte que dans la plupart des pays. Ensuite c'est en septembre 2021 que Le Salvador est devenu l'un des premiers pays à adopter le Bitcoin comme monnaie légale, le gouvernement a lancé un programme de minage, consommateur d'électricité. Enfin cette hausse est aussi l'effet de températures élevées, combinées à la hausse du niveau de vie, qui a augmenté l'usage de la climatisation.
Après l'explosion de la demande fin 2021, la tendance est repartie légèrement à la hausse jusqu'en 2025 passant de 0,6 à 0,65 sur la période

### 1.2- Saisonnalité (monthplot)

Ici nous cherchons à savoir s'il y a saisonnalité ou non dans nos données, s'il y en a, nous devrons effectivement la retirer afin que nos futurs tests soient effectués dans de bonnes conditions.  

![](figures/monthplot.png)

On remarque que la saisonnalité ici est très faible avec certains mois qui surconsomment d'autres, mais rien de flagrant. 
Dans le doute, je préfère retirer la saisonnalité, bien que très mince. 

### 1.3- Demande d'électricité sans saisonnalité 

![](figures/demande_desaisonnalisee.png)

 Cela confirme bien ce qu'on a affirmé précédemment avec une stagnation sur la période 2019-2021 puis une forte hausse fin 2021 et à partir de 2023 jusqu'à peu près maintenant une légère tendance croissante marquée par de fortes fluctuations 

## Tests de racine unitaire

L'étape cruciale de la modélisation d'une série temporelle réside dans l'étude de son processus générateur de données (**PGD**) et, plus précisément, de sa **stationnarité**. Une série est dite stationnaire si ses propriétés statistiques ne dépendent pas du temps : son espérance ne dépend pas du temps, sa variance est finie et l'autocorrélation ne dépend pas du temps.

Si la série n'est pas stationnaire, elle peut appartenir à deux types de processus :

* **TS (Trend Stationary) :** La non-stationnarité est due à une tendance déterministe. La série fluctue autour d'une droite de tendance.
* **DS (Difference Stationary) :** La non-stationnarité est due à une tendance stochastique (racine unitaire). Il est alors nécessaire de différencier la série ($\Delta X_t$) pour la rendre stationnaire.

Afin de savoir si la série est stationnaire, nous utilisons quatre tests : DF, ADF, Zivot-Andrews (ZA) et Lee-Strazicich (LS).

## 2- Le Test de Dickey-Fuller (DF)

Pour distinguer ces processus, nous utilisons d'abord le test de **Dickey-Fuller**, estimé par les Moindres Carrés Ordinaires (MCO).

### 2.1- Spécification sans constante ni tendance (« none »)

La démarche descendante (modèle avec tendance, puis avec dérive) est détaillée en annexe : ni la tendance ni la constante ne sont significatives, on retient donc la spécification « none ».

L'équation finale estimée est la suivante :
$$\Delta X_t = (\rho - 1) X_{t-1} + \epsilon_t$$

Cette étape est cruciale car elle nous permet de tester directement la présence d'une racine unitaire (non-stationnarité de type DS) via l'hypothèse sur le coefficient $(\rho - 1)$ :

* **$H_0 : \rho - 1 = 0$** (Le processus possède une racine unitaire, il est non stationnaire de type DS)
* **$H_a : |\rho| < 1$** (Le processus est stationnaire de type AR(1))

```r
summary(ur.df(D_Salvador_sans_saison, type = "none", lags = 0))
```

**Conclusion du test et décision statistique**

Pour finaliser notre procédure, nous comparons la statistique de test calculée à la valeur critique tabulée par Dickey et Fuller. 

D'après les résultats obtenus :
* **Statistique de test ($\tau_1$) :** $-1,9826$
* **Valeur critique à 5 % :** $-1,95$

**Règle de décision :**
Comme notre statistique est inférieure à la valeur critique ($-1,9826 < -1,95$), elle se situe dans la zone de rejet de l'hypothèse nulle. 

> **Conclusion :** Nous rejetons $H_0$ au seuil de 5 %. Le processus ne possède pas de racine unitaire. Il s'agit donc d'un processus **stationnaire** qui peut être modélisé par une structure autorégressive d'ordre 1 (**AR(1)**).

**Limite et validation du test**

Il est primordial de noter que la validité de cette conclusion repose sur une hypothèse forte : l'absence d'autocorrélation des résidus. Pour que le test de Dickey-Fuller simple soit fiable, les aléas ($\epsilon_t$) doivent être un **bruit blanc**. 

Si cette condition n'est pas respectée, les résultats pourraient être biaisés. Il conviendrait alors de réaliser un test de **Dickey-Fuller Augmenté (ADF)** en ajoutant des retards de la variable dépendante pour blanchir les résidus.

### 2.2- Analyse de l'autocorrélation des résidus

![](figures/residus_df.png)

L'examen du graphique de la fonction d'autocorrélation partielle (**PACF**) révèle une corrélation significative à l'ordre **13** (légère à l'ordre 14 mais trop faible selon moi j'ai donc décidé de garder 13). Ce résultat est crucial : il indique que les résidus de notre précédente régression ne sont pas indépendants et ne se comportent pas comme un **bruit blanc**.

Dans ce contexte, les statistiques de Dickey-Fuller simple sont biaisées. Pour corriger cette autocorrélation, nous devons utiliser le test **ADF (Augmented Dickey-Fuller)**. Ce test consiste à ajouter des termes de retards de la variable dépendante ($\Delta X_{t-p}$) à l'équation de test afin de capturer la dynamique des erreurs et de "blanchir" les résidus.

## 3- Test de Dickey-Fuller augmenté (ADF)

### 3.1- Test ADF « none » avec 13 retards

Les critères d'information MAIC et BIC (voir annexe) retiennent un nombre de retards nul, ce qui laisserait des résidus autocorrélés.

Par conséquent, nous imposons le nombre de retards maximal correspondant à l'ordre de l'autocorrélation des aléas que nous avions trouvé, soit **$p = 13$**. 

Compte tenu des résultats de notre procédure descendante effectuée lors du test de Dickey-Fuller simple, nous nous concentrons directement sur la spécification **"none"** (sans tendance ni constante). L'objectif est de vérifier si la structure de retard imposée permet de valider la stationnarité tout en capturant la dynamique de la série.

L'équation du test ADF avec 13 retards s'écrit désormais :
$$\Delta X_t = (\rho - 1) X_{t-1} + \sum_{p=1}^{13} \gamma_p \Delta X_{t-p} + \epsilon_t$$

Avant d'interpréter la racine unitaire, nous devons nous assurer que le choix de $p=13$ est statistiquement pertinent. Pour cela, nous testons la significativité du coefficient associé au dernier retard introduit :

* **$H_0 : \gamma_{13} = 0$** (Le 13ème retard n'est pas significatif)
* **$H_a : \gamma_{13} \neq 0$** (Le 13ème retard contribue significativement à l'explication de la série)

Si ce retard est significatif, il faudra ensuite tester : 
H0 : ρ−1 = 0 
Ha : ρ−1 < 0
Cela nous permettra de savoir si la conclusion du test DF peut être acceptée.

```r
summary(ur.df(D_Salvador_sans_saison, type = "none", lags = 13))
```

L'analyse des coefficients du modèle ADF révèle que le 13ème retard ($\gamma_{13}$) est statistiquement significatif au seuil de 10 %. 

En effet :
* **Test de Student :** $|t_{calc}| = 1,848 > 1,645$ (valeur critique à 10 %).
* **P-value :** $0,0738 < 0,10$.

Cette significativité valide notre intuition graphique initiale et confirme que l'inclusion de 13 retards était nécessaire pour capter la dynamique de la série et garantir que les résidus ne soient plus autocorrélés. Le modèle est désormais correctement spécifié pour conclure sur la stationnarité.

*Test de la racine unitaire et conclusion finale*

Nous pouvons maintenant procéder au test de l'hypothèse de racine unitaire sur le coefficient $(\rho - 1)$ :

* **$H_0 : \rho - 1 = 0$** (Processus non stationnaire de type DS)
* **$H_a : \rho - 1 < 0$** (Processus stationnaire)

**Résultats du test :**
* Statistique de test calculée ($\tau_1$) : **$-0,5$**
* Valeur critique au seuil de 5 % : **$-1,95$**

**Décision :**
On observe que **$-0,5 > -1,95$**. La statistique de test se situe dans la zone d'acceptation de l'hypothèse nulle. 

> **Conclusion :** Nous ne pouvons pas rejeter l'hypothèse nulle $H_0$. La série comporte une racine unitaire. Le Processus Générateur de Données (PGD) est donc de type **DS (Difference Stationary)**. 

Cela signifie que pour stationnariser cette série d'électricité, il ne suffira pas de retirer une tendance déterministe ; il faudra appliquer une **différenciation première** à la série.

## 4- Prise en compte des ruptures structurelles : Le test de Zivot-Andrews

Bien que le test ADF conclue à la présence d'une racine unitaire (processus **DS**), ce résultat doit être interprété avec prudence. En effet, la puissance du test ADF est considérablement réduite en présence de **ruptures structurelles**. 

Face à un choc brutal, tel que la crise du COVID-19 au Salvador, le test ADF a tendance à confondre un changement de palier déterministe avec une non-stationnarité permanente. La série pourrait en réalité être stationnaire autour d'une tendance rompue, mais l'ADF interprète ce saut de niveau comme une persistance infinie des chocs.

**Présentation du test de Zivot-Andrews (1992)**

Afin de lever ce doute, nous procédons au test de **Zivot-Andrews**. Contrairement à l'ADF, ce test permet d'évaluer l'hypothèse de racine unitaire en autorisant une rupture structurelle endogène (dont la date est déterminée par les données).

Les hypothèses du test sont les suivantes :
* **$H_0$ :** Le processus est de type **DS sans rupture structurelle**.
* **$H_a$ :** Le processus est de type **TS avec une rupture structurelle** unique à une date inconnue $T_B$.

### 4.1- Spécification « intercept »

La spécification « both » (rupture de niveau et de pente) a d'abord été estimée (voir annexe) : la rupture de pente n'est pas significative.

L'équation se simplifie et devient :
$$y_t = \beta_0 + \beta_1 t + \rho y_{t-1} + \delta_1 DU_t(T_B) + \sum_{j=1}^{k} \gamma_j \Delta y_{t-j} + \epsilon_t$$

Où $DU_t(T_B)$ capture uniquement le saut de palier (le choc de niveau) à la date $T_B$. Les hypothèses de test restent inchangées :

* **$H_0 : \rho = 1$** (Série non stationnaire DS)
* **$H_a : |\rho| < 1$** (Série stationnaire TS avec rupture de niveau)

```r
summary(ur.za(D_Salvador_sans_saison,model="intercept",lag=13))
```

Avant de conclure sur la stationnarité, nous validons la pertinence des variables introduites dans cette spécification :

* **Rupture de niveau ($\delta_1$)** : La p-value associée au coefficient de la variable *du* est de $2,07 \times 10^{-5}$. Elle est largement inférieure à 0,05, ce qui confirme que la rupture structurelle de niveau est hautement significative.
* **Constante ($\beta_0$)** : Le coefficient de l'intercept demeure significatif, justifiant son maintien dans le modèle.
* **Correction de la dynamique ($\gamma_1$)** : Le premier retard est significatif au seuil de 5 % ($p = 0,0475 < 0,05$), validant la prise en compte de la structure de retard.

La spécification "intercept" est donc statistiquement validée. Nous pouvons maintenant interpréter le test de racine unitaire.

**Résultats du test de Zivot-Andrews :**
* **Statistique de test calculée ($\tau$)** : $-4,955$
* **Valeur critique (seuil 5 %)** : $-4,80$

**Décision statistique :**
On observe que **$-4,955 < -4,80$**. La statistique calculée est plus négative que la valeur critique : elle tombe dans la zone de rejet de l'hypothèse nulle.

>Nous rejetons l'hypothèse nulle $H_0$ de racine unitaire au seuil de 5 %. Contrairement à ce que suggérait le test ADF, le test ZA suggère qu'il n'y a pas de racine unitaire donc que le PGD est TS avec un unique changement structurel. On ne peut cependant pas en faire une conclusion définitive, le PGD pourrait être DS avec changements structurels. 

**Conclusion**
Bien que le test de Zivot-Andrews nous ait permis d'identifier une première rupture, il présente une limite théorique importante : il suppose l'absence de rupture sous l'hypothèse nulle ($H_0$). Cela peut conduire à des **biais de rejet** (conclure à tort à la stationnarité) si la série possède réellement une racine unitaire accompagnée de changements structurels.

## 5- Test de Lee et Strazicich (LS)

Pour consolider nos résultats, nous utilisons le test de **Lee et Strazicich (LS)**. Ce test est une généralisation du test de racine unitaire de **Schmidt et Phillips (1992)**. Sa force réside dans sa capacité à autoriser des changements structurels (ruptures) aussi bien sous l'hypothèse nulle ($H_0$) que sous l'hypothèse alternative ($H_a$). De plus, il permet d'identifier jusqu'à **deux dates de rupture endogènes**.

### 5.1- Principes et spécifications du test

Deux spécifications sont possibles :

* **Le modèle "crash"** : autorise uniquement des changements de niveau (*intercept*).
* **Le modèle "break"** : autorise des changements de niveau et de pente (*tendance*).

**Hypothèses du test**

Contrairement aux tests précédents, le Processus Générateur de Données (**PGD**) intègre les ruptures dans les deux scénarios :

* **$H_0 : \phi = 0$** : La série possède une racine unitaire, le PGD est DS avec un changement structurel .
* **$H_a : \phi < 0$** : Le PGD est TS, avec un changement structurel.

Cette propriété rend le test LS beaucoup plus robuste : il ne risque pas de rejeter $H_0$ par erreur simplement parce qu'une rupture structurelle n'aurait pas été modélisée sous l'hypothèse nulle.

Pour rester cohérent avec ce qu'on a vu précédemment on décide d'utiliser la spécification crash, car on avait trouvé que le coefficient associé à la pente qui n'était pas significatif. 

### 5.2- Modèle « crash » à une rupture

Le test repose sur l'estimation d'un modèle en différence pour prévenir les régressions fallacieuses. Nous utilisons 2 équations différentes selon l'hypothèse faite.

Sous H0 on estime le modèle :
$$ H_0 : y_t = u_0 + d_1 B_{1t} + y_{t-1} + v_{1t}$$
Sous Ha on estime le modèle  :
$$ H_a : y_t = u_0 + \gamma \, t + d_1 D_{1t} + v_{1t}$$

Où $\tilde{S}_t$ représente la série détrendée. L'hypothèse nulle de racine unitaire est testée via la statistique $t$ associée au coefficient $\phi$.

---

On met lag à 5, qui est notre seuil maximal dans le cours, car notre série a une forte autocorrélation. 

Afin de pousser l'investigation au maximum de sa rigueur, nous appliquons le test de Lee et Strazicich avec une seule date de rupture, spécification où il est le plus puissant ; la version à deux ruptures figure en annexe. 

```r
source("LeeStrazicichUnitRootTest.R")

myBreaks <- 1
myModel <- "crash"
myLags <- 5
myLS_test <- ur.ls(y= D_Salvador_sans_saison , model = myModel, breaks = myBreaks, lags = myLags, 
                   method = "GTOS",pn = 0.1, print.results = "print" )
```

**Identification des ruptures structurelles**

Le test identifie une rupture :
* **Rupture ($\lambda_1 = 0,4$) :** position **24**. La série désaisonnalisée commence en janvier 2020 (60 observations) : la rupture se situe donc en **décembre 2021**, au moment de la forte hausse de la demande observée en partie 1.

Cette date marque un point où le niveau de la série a été modifié par un événement exogène.

**Diagnostic de stationnarité**

Pour valider l'hypothèse de stationnarité, nous comparons la statistique calculée a la valeur critique spécifique à la localisation de la rupture ($\lambda_1=0.4$) :

| Indicateur | Valeur |
| :--- | :--- |
| **Statistique de test ($LM$-stat)** | **$-3,253$** |
| Valeur critique à 5 % | **$-3,566$** |

**Règle de décision :**
On observe que **$-3,253 > -3,566$**. La statistique calculée est supérieure à la valeur critique au seuil de 5 %. 

> **Conclusion finale du projet :** Même en autorisant une rupture structurelle endogène, nous ne pouvons pas rejeter l'hypothèse nulle ($H_0$) de racine unitaire, le PGD est DS.

**Limite :** le nombre de retards retenu par le test reste indéterminé, probablement parce que la série ne compte que 60 observations. Une version bootstrap du test permettrait de fiabiliser ce résultat.

## Annexe

### A.1- Dickey-Fuller : spécification avec tendance (« trend »)

Ce test repose sur l'estimation par les Moindres Carrés Ordinaires (MCO) de l'équation suivante, dans sa spécification la plus complète (dite **"trend"**) :

$$\Delta X_t = (\rho - 1) X_{t-1} + \beta_0 + \beta_1 t + \epsilon_t$$

Où :
* $\beta_0$ est la constante .
* $\beta_1 t$ représente le coefficient associé à la tendance.

Nous adoptons une démarche descendante en commençant par le modèle avec tendance et constante. La première étape consiste à tester la présence de la tendance déterministe via l'hypothèse suivante :

> **$H_0 : \beta_1 = 0$ et ρ−1 = 0** (Absence de tendance déterministe, le PGD est DS)  
> **$H_a : \beta_1 \neq 0$ et |ρ|<1 ** (Présence d'une tendance déterministe, le PGD est TS)

Si nous ne pouvons pas rejeter $H_0$, nous simplifierons le modèle vers une spécification avec dérive seule ("drift"), puis sans constante ("none"), afin d'identifier précisément la nature du PGD.

```r
library(urca)
summary(ur.df(D_Salvador_sans_saison, type = "trend", lags = 0))
```

L'analyse des résultats du premier modèle (avec tendance) nous indique que la p-value associée au coefficient de la tendance ($\beta_1$) est de **0,837**. 

Au seuil de significativité de 5 % (0,05), nous avons :
> **$0,837 > 0,05$** : Nous ne pouvons pas rejeter l'hypothèse nulle $H_0 : \beta_1 = 0$.

Le coefficient de la tendance n'est donc pas statistiquement significatif. Cela signifie que le processus ne semble pas comporter de tendance déterministe linéaire.Nous devons donc passer à une spécification plus contrainte, le modèle avec **dérive (drift)** seule.

### A.2- Dickey-Fuller : spécification avec dérive (« drift »)

L'équation estimée devient :
$$\Delta X_t = (\rho - 1) X_{t-1} + \beta_0 + \epsilon_t$$

Dans cette nouvelle étape, nous testons :
>**$H_0 : \beta_0 = 0$ et ρ−1 = 0** (Absence de dérive)
>**$H_a : \beta_0 \neq 0$ et |ρ|<1** (Présence d'une dérive)

```r
summary(ur.df(D_Salvador_sans_saison, type = "drift", lags = 0))
```

L'analyse du modèle avec dérive (**drift**) nous montre que la p-value associée au coefficient de la constante ($\beta_0$) est de **0,116**. 

En comparant au seuil de risque habituel de 5 % :
> **$0,116 > 0,05$** : Nous ne pouvons pas rejeter l'hypothèse nulle $H_0 : \beta_0 = 0$.

Le coefficient $\beta_0$ n'est pas statistiquement significatif. Conformément à la stratégie descendante de Dickey-Fuller, nous simplifions une dernière fois notre modèle pour aboutir à la spécification la plus sobre, dite **"none"** (sans tendance ni constante).

### A.3- Choix des retards : critère MAIC

Afin de pallier l'autocorrélation des résidus observée sur la PACF, nous devons déterminer le nombre optimal de retards à inclure dans le test ADF. Pour ce faire, nous utilisons le critère MAIC (Modified Akaike Information Criterion).

```r
summary(CADFtest(D_Salvador_sans_saison, type = "none", criterion = "MAIC", max.lag.y = pmax))
```

L'application du critère MAIC nous indique un nombre de retards optimal nul (*Max lag diff = 0*). Ce résultat suggère que le critère MAIC, dans sa tentative de corriger la non-stationnarité, ne parvient pas à identifier une structure de retard significative pour blanchir les résidus de cette série spécifique.

### A.4- Choix des retards : critère BIC

Afin d'obtenir une estimation plus robuste et plus parcimonieuse, nous décidons de basculer vers le critère **BIC** (*Bayesian Information Criterion*).

```r
summary(ur.df(D_Salvador_sans_saison,type="none",lag=pmax,selectlag="BIC"))
```

Malgré l'application des critères d'information BIC et MAIC, le nombre de retards optimal sélectionné reste nul. Cependant, nos analyses graphiques précédentes (PACF) ont mis en évidence une autocorrélation persistante, notamment à l'ordre 13. Ignorer ces corrélations en utilisant un retard nul reviendrait à accepter un test de Dickey-Fuller dont les résidus sont autocorrélés, ce qui biaiserait nos conclusions.

Les critères d'information BIC et MAIC donnant un nombre de retards optimal nul, nous imposons le nombre de retards maximal correspondant à l'ordre de l'autocorrélation des aléas que nous avions trouvé, soit **$p = 13$**. 

### A.5- Zivot-Andrews : spécification « both »

Nous commençons par estimer la spécification la plus complète, dite **"both"**, qui autorise une rupture à la fois sur la constante (intercept) et sur la pente (tendance). Soit $T_B$ la date de rupture, nous introduisons les variables muettes suivantes :
* $DU_t(T_B)$ : modélise un changement de niveau.
* $DT_t(T_B)$ : modélise un changement de pente.

L'équation estimée est la suivante :
$$y_t = \beta_0 + \beta_1 t + \rho y_{t-1} + \delta_1 DU_t(T_B) + \delta_2 DT_t(T_B) + \sum_{j=1}^{k} \gamma_j \Delta y_{t-j} + \epsilon_t$$

Le test porte sur le paramètre de persistance :
* **$H_0 : \rho = 1$** (Racine unitaire)
* **$H_a : |\rho| < 1$** (Stationnarité avec rupture)

```r
summary(ur.za(D_Salvador_sans_saison,model="both",lag=13))
```

L'analyse des résultats de la spécification **"both"** montre que le coefficient associé au changement de pente ($\delta_2$), représenté par la variable $dt$, n'est pas statistiquement significatif. 

En effet :
> **P-value ($dt$) : $0,311 > 0,05$** : Nous ne pouvons pas rejeter l'hypothèse nulle de nullité du coefficient au seuil de 5 %.

Puisque le changement de pente n'apporte pas de gain d'information statistiquement significatif, le modèle "both" apparaît comme sur-paramétré. Nous devons privilégier le modèle le plus simple capable d'expliquer les données. Nous passons donc à la spécification **"intercept"**, qui se concentre uniquement sur la rupture de niveau.

### A.6- Lee-Strazicich : modèle « crash » à deux ruptures

$$ H0 : y_t = u_0 + d_1 B_{1t} + d_2 B_{2t} + y_{t-1} + v_{1t}$$
$$ H_a : y_t = u_0 + \gamma \, t + d_1 D_{1t} + d_2 D_{2t} + v_{1t}$$

Où $\tilde{S}_t$ représente la série détrendée. L'hypothèse nulle de racine unitaire est testée via la statistique $t$ associée au coefficient $\phi$.

* **$H_0$** : présence d'une racine unitaire, le PGD est DS avec changements structurels
* **$H_a$** : le PGD est TS avec changements structurels

```r
source("LeeStrazicichUnitRootTest.R")

myBreaks <- 2
myModel <- "crash"
myLags <- 5
myLS_test <- ur.ls(y= D_Salvador_sans_saison , model = myModel, breaks = myBreaks, lags = myLags, 
                   method = "GTOS",pn = 0.1, print.results = "print" )
```

**Identification des ruptures structurelles**

Le test identifie deux ruptures majeures aux positions suivantes :
* **Première rupture ($\lambda_1 = 0,4$) :** position **24**, soit décembre 2021.
* **Seconde rupture ($\lambda_2 = 0,6$) :** position **35**, soit novembre 2022.

Ces deux dates marquent des points d'inflexion critiques où la structure de la série (niveau et/ou pente) a été modifiée par des événements exogènes.

**Diagnostic de stationnarité**

Pour valider l'hypothèse de stationnarité, nous comparons la statistique calculée aux valeurs critiques spécifiques à la localisation des ruptures ($\lambda_1=0.4$ et $\lambda_2=0.6$) :

| Indicateur | Valeur |
| :--- | :--- |
| **Statistique de test ($LM$-stat)** | **$-4,544$** |
| Valeur critique à 1 % | $-6,45$ |
| Valeur critique à 5 % | **$-5,67$** |
| Valeur critique à 10 % | $-5,31$ |

**Règle de décision :**
On observe que **$-4,544 > -5,67$**. La statistique calculée est supérieure (moins négative) à la valeur critique au seuil de 5 %. 

> **Conclusion :** Même en autorisant deux ruptures structurelles endogènes, nous ne pouvons pas rejeter l'hypothèse nulle ($H_0$) de racine unitaire, le PGD est DS.

