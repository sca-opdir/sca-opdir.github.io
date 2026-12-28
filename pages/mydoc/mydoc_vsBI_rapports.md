---
title: Rapports BI
keywords: BI
last_updated: June 18, 2024
tags: [BI]
summary: "liste des rapports BI"
sidebar: mydoc_sidebar
permalink: SAPwebi_rapports.html
folder: mydoc
---

<style>
  .titre-rouge {
  color: red;
  font-weight: bold; /* optionnel */
}

.accordion details {
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-bottom: 0.5rem;
  padding: 0.4rem 0.6rem;
  background: #f8f9fa;
}

/* 2e niveau : un peu décalé visuellement */
.accordion details details {
  margin-top: 0.4rem;
  margin-left: 1rem;
  background: #ffffff;
}

.accordion summary {
  cursor: pointer;
  font-weight: 600;
  list-style: none;
}

.accordion summary::-webkit-details-marker {
  display: none; /* enlève le triangle par défaut */
}

.accordion summary::before {
  content: "▸";
  display: inline-block;
  margin-right: 0.4rem;
  transition: transform 0.2s ease;
}

/* flèche tournée quand c'est ouvert */
.accordion details[open] > summary::before {
  transform: rotate(90deg);
}

.accordion ul {
  margin-top: 0.4rem;
  margin-bottom: 0;
}

  /* Description complémentaire des rapports BI */
.info-rapport {
  font-size: 0.85em;
  color: #777;
  font-style: italic;
  margin-top: 3px;
}

/* Symbole d'information automatique */
.info-rapport::before {
  content: "ⓘ";
  font-style: normal;
  margin-right: 5px;
  color: #888;
}
</style>

<div class="accordion">

<details>
  <summary>
  <span class="titre-rouge">contrôle_données_SAP</span> : vérification des données SAP
</summary>
  <details>
    <summary>attributs</summary>
    <ul>

      
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AXlKrnPm_aRMqY2SHBgsWfM" target="blank">check_ARF_et_BCE</a> : surfaces avec attributs non-recours PPh grandes cultures (ARF) et bande culturale extensive (BCE) (incompatibles) <div class="info-rapport">il n'y a pas de paiement ARF si la surface a l'attribut BCE, permet de vérifier si cela concerne beaucoup d'exploitations/surfaces</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AVouHcTjnO1Kk8rK88ovEHc" target="blank">check_attributs_et_inscriptions</a> : vérifier insc. PPh exploitation <-> attribut sur les surfaces <div class="info-rapport">permet par exemple de vérifier que les attributs des surfaces sont bien enlevés lorsque l'inscription est enlevée au niveau exploitation ou que des attributs n'ont pas été rajoutés avec l'outil de modifs en masse à des exploitations qui n'avaient pas l'inscription</div></li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AX5JwYVrpQNLkkFQRP21lS0" target="blank">check_attributs_et_inscriptions_v2</a> : vérifier insc. PPh exploitation <-> attribut sur les surfaces (v2, jointure externe)<div class="info-rapport">idem que précédent, autre façon de le réaliser</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Aa6eu6YiSdhIjjA_WQ7qZW0" target="blank">check_durée_engagement_HER</a> : vérifier durée d'engagement surfaces avec attribut HER <div class="info-rapport">permet de vérifier le respect de la durée d'engagement pour les surfaces de cultures prérennes</div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATU25SDvH29Gocd1Uk1Mk50" target="blank">check_GIWR_et_BCE</a> : surfaces avec attributs céréales rangées larges (GIWR) et bande culturale extensive (BCE) <div class="info-rapport">liste des surfaces avec ces attributs SPB</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdO_tZliyEpBniIOod_3tnA" target="blank">check_HER_et_BCE</a> : surfaces avec attributs non-recours herbicides (HER) et bande culturale extensive (BCE) (incompatibles)<div class="info-rapport">il n'y a pas de paiement HER si la surface a l'attribut BCE, permet de vérifier si cela concerne beaucoup d'exploitations/surfaces</div></li> 
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AVHbyVOBdrNHlWr8OoBENnQ" target="blank">check_valeur_année_d'engagement</a> : vérifier durée d'engagement<div class="info-rapport">vérifier le respect de la durée d'engagement pour les programmes non-recours PPh cultures pérennes </div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWNwvUWtai5EsQms78YX1Vk" target="blank">check_valeur_année_d'engagement_parbetpar</a> : comparaison par betpar surf. insc. non-rec. PPh 24-25 (vérifier durée d'engagement)<div class="info-rapport">idem précédent, vérificaton par betpar pour 2 années consécutives</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Ac0xLOCYzXdDrW8g_wEIpDo" target="blank">liste_Bio_sans_HER</a> : surfaces BIO éligibles sans attributs HER <div class="info-rapport">liste des surfaces bio qui n'ont pas l'attribut HER (respecte par définition les exigences)</div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AXwq6d_F_gtNi2sawBkop1k" target="blank">liste_surfBio_sans_HER</a> : surfaces BIO éligibles sans attributs HER<div class="info-rapport">idem précédent, autre version</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ARsD0WJdQd1AjjIj4fLofpQ" target="blank">liste_surfBio_sans_HER_v3</a> : surfaces BIO éligibles sans attributs HER<div class="info-rapport">idem précédent, autre version</div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AY5t7nS5c_VGpuuYJ5FS_2o" target="blank">list_surfBio_sans_HER_v4</a> : surfaces BIO éligibles sans attributs HER <div class="info-rapport">idem précédent, autre version</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AXpH1yQ7htRLro19Gk9U5vA" target="blank">liste_surfBio_sans_HER_vquic</a> : surfaces BIO éligibles sans attributs HER<div class="info-rapport">idem précédent, autre version - version la plus rapide</div></li>
    </ul>
  </details>

    <details>
    <summary>biodiversité</summary>
    <ul>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWmt88S..rNCg3HxzyeFa4I" target="blank">check_céréalesrangéeslarges_surfréseau</a> : surf. céréales rangées larges <> surf. réseau<div class="info-rapport">différence entre la surface réseau et la surface céréales rangées large pour les surfaces avec cet attribut </div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZ6gIEDSa2dOvK._GyIwL7w" target="blank">check_changements_réseaux</a> : codes réseau gagnés ou perdus par exploitation<div class="info-rapport">changement dans les codes réseau de l'exploitation (vérifier après transfert de surfaces si gain de nouveaux réseaux)</div></li>  
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdvXxNGPeLdEqQ9YmW1eBhY" target="blank">check_ratio_nbre_arbres_921-924_908A-B</a> : nombre de 908/921/922/923/924 par m2<div class="info-rapport">permet de vérifier la plausibilité de la déclaration des arbres SPB</div></li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQ.8fVnQ9l5NiddD6mzva_c" target="blank">check_ratio_nbre_arbres_921-924_908A-B_v2</a> : nombre de 908/921/922/923/924 par m2 <div class="info-rapport">idem précédent, avec filtres et plus d'infos</div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AapsUZkdPxVHqhKAlmC_bF8" target="blank">check_SPB_zone</a> : jachères et ourlets dans des zones qui ne donnent pas droit aux contributions<div class="info-rapport">vérifier s'il y a des jachères/ourlets déclarés dans des zones où ils ne reçoivent pas de contributions</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AVe4gfaNifVAp07IGILGp5s" target="blank">check_surfaces_réseau</a> : surf. réseau sans num. réseau ; surf. réseau > surf. exp. ; surf. réseau > surf. SPB1 ; num. réseau sans surf. réseau ; surf. réseau sans droit contrib.<div class="info-rapport">vérification des m2 de surface réseau</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ARUHxGaWU21Foxao83IiQKY" target="blank">check_surfaces_SPB</a> : surf. SPB1 <> surf. exploitée ; surf. SPB1/2 > surf. exploitée ; cc. SPB sans surf. SPB1 ; surf. SPB2 > surf. SPB1 ; année SPB non valide ; année SPB sans surf. SPB ; surf. SPB sans droit contrib. ; droit contrib. sans surf. SPB<div class="info-rapport">vérification des m2 de surface SPB1</div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATxU0giaDZBIk0zXM0GRklg" target="blank">check_surfaces_SPB_estivage</a> : vérification des surfaces SPB1 et SPB2 pour les exploitations de forme 5<div class="info-rapport">comme il n'y a que de la SPB2 pour les exploitations d'estivage, vérifier qu'il y a la même quantité de SPB1 et SPB2</div></li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Ad6w3M_oUwdPhdG8iawXqXM" target="blank">liste_nbr_min_arbres_q1</a> : vérifier nombre minimal arbres Q1 atteint<div class="info-rapport">les contributions Q1 pour les arbres ne sont versées que si un nombre minimum d'arbres Q1 (K_BD_MINBAUM) est atteint</div></li>  
    </ul>
  </details>
  <details>
    <summary>estivage</summary>
    <ul>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ASWrmzVcv1tMgRcKOMTRD10" target="blank">check_charges_usuelle_effective</a> : vérifications PN autorisés <-> PN estivés<div class="info-rapport">vérification charge usuelle <-> charge effective pour les exploitations d'estivage</div></li>
    </ul>
  </details>  
  <details>
    <summary>exploitations</summary>
    <ul>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AXUijSbcoHVBuRqCkz9YQNk" target="blank">check_exploitations_animaux_sans_BDTA</a> : vérifier que toutes les exploitations avec UGB ont un numéro BDTA</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Abqj5g17f6ROpgyEATTI5wE" target="blank">check_indications_générales_v2</a> : vérification des indications générales (très lent à l'ouverture)<div class="info-rapport">vérifier les indications générales en fonction des données des exploitations (cette version ne tient pas compte des UP)</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQ2NQuLipg5KlBk_SqjtF7M" target="blank">check_indications_générales_v3_animaux</a> : vérification des indications générales, en lien avec les animaux en prenant en compte les UP<div class="info-rapport">idem précédent, pour les indications générales en lien avec les animaux (les animaux des UP sont ramenés au niveau de l'explotiation parent, mais pas les indications générales car celles du parent seulement sont déterminantes pour le paiement)</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AaoK5dqMfI9OuTzwXoqJkzc" target="blank">check_indications_générales_v3_QP</a> : vérification des indications générales, en lien avec QP en prenant en compte les UP<div class="info-rapport">idem précédent, pour les indications générales en lien avec la qualité du paysage (les mesures des UP sont ramenées au niveau de l'explotiation parent, mais pas les indications générales car celles du parent seulement sont déterminantes pour le paiement)</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQ8Wd6CFdxREg3zKENIeiL8" target="blank">check_indications_générales_v3_surfaces</a> : vérification des indications générales, en lien avec les surfaces en prenant en compte les UP<div class="info-rapport">idem précédent, pour les indications générales en lien avec les données de surface (les surfaces des UP sont ramenées au niveau de l'explotiation parent, mais pas les indications générales car celles du parent seulement sont déterminantes pour le paiement)</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQVZjLzuD2BOoUd9LfPTGUM" target="blank">check_inscriptions_OC_région</a> : vérification inscription OC ACAV <-> BVO, Haut<->Bas-VS<div class="info-rapport">permet d'identifier les exploitations du Haut-VS inscrites ACAV et celles du Bas-VS inscrites BVO</div> </li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQkxyjKlJj9LvmgAZAtbDC0" target="blank">comparaison_écritures_ordres</a> : comparer les montants des ordres et écritures<div class="info-rapport">vérifier les montants des ordres de l'onglet Ecritures vs. ceux des onglets Acompte/Paiement</div> </li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYXjQwyAu_VOkJrfFRvSG_A" target="blank">exploitations_supp_avec_paiements</a> : vérifier que les exploitations qui ont eu un paiement ou un acompte ne sont pas marquées pour suppression</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWxBrABbr9JNt9ZIyWf82Og" target="blank">liste_exploitations_99_numBDTA</a> : ne doit pas être en forme 99 si num. BDTA<div class="info-rapport">permet de vérifier que les exploitations sans pdir avec numéro BDTA ou UGB sont en forme 15 et pas 99</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWYA7YAWYEhGpjJd0YEtG7Y" target="blank">liste_exploitations_liées_supp</a> : exploitation avec exploit. parent ou enfant marquée pour supp. <div class="info-rapport">vérifier que les exploitations ne sont pas liées à une exploitation parent ou enfant marquée pour suppression</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AVuIqeMGF0lCifgurwRVJiw" target="blank">liste_exploitations_parents_OC</a> : exploitations de forme 1,2,6 sans OC et dont le parent n'a pas d'OC non plus<div class="info-rapport">lister les exploitations qui n'ont pas d'OC, en prenant en compte leur exploitation parent</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AfmOamD8pFFHosh2uRVifNw" target="blank">liste_inscriptions_ajoutées</a> : liste des demandes de contributions qui n'avaient pas l'inscription l'année précédente<div class="info-rapport">lister les demandes de contributions "B" qui n'ont pas l'inscription "A" l'année précédente (ajout manuel)</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQXcas5f9blPvfzPP3LMCfw" target="blank">liste_réductions_formExp</a> : réductions sur exploitations de forme non valide (vérif. par ex. pas saisie sous forme 2)<div class="info-rapport">vérifier que les réductions sont saisies sous des exploitations de forme avec pdir </div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYI4kt.C6hNNqSn1D45wi4o" target="blank">vérification_membres_communautés</a> : vérifier que les exploitations de forme 6, 14 et 16 ont bien des exploitations membre <div class="info-rapport">vérifier que les exploitations qui sont sous forme de communautés ont bien des exploitations membres associées</div></li>     
    </ul>
  </details>
  <details>
    <summary>mode de culture</summary>
    <ul>
                    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AcO7INJwrpVGqpZUBvit1f0" target="blank">check_exploitations_mixtes</a> : exploitations avec surfaces PI et BIO<div class="info-rapport">vérifier principe globalité BIO/PI</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AcEusIknoPBMrTzdVZfGnjI" target="blank">check_PI_BIO_arbo</a> : vérification cohérence BIO/PI mode de culture <-> OC (arboriculture)<div class="info-rapport">vérifier cohérence entre mode des surfaces et OC pour la catégorie arboriculture</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZR4pDsUJ3VFrAPQ1SYCbmA" target="blank">check_PI_BIO_aromatiques</a> : vérification cohérence BIO/PI mode de culture <-> OC (plantes aromatiques)<div class="info-rapport">idem précédent pour la catégorie plantes aromatiques</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AbZdYmuPusFPjttw528FuQk" target="blank">check_PI_BIO_grandescult</a> : vérification cohérence BIO/PI mode de culture <-> OC (grandes cultures)<div class="info-rapport">idem précédent pour la catégorie grandes cultures</div></li>
              <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Aa17XUbrQPFPu6vLv1pKF2c" target="blank">check_PI_BIO_maraich</a> : vérification cohérence BIO/PI mode de culture <-> OC (maraichage)<div class="info-rapport">idem précédent pour la catégorie maraichage</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AfJSSGPhS4hBsa_i4.cZbR4" target="blank">check_PI_BIO_petits_fruits</a> : vérification cohérence BIO/PI mode de culture <-> OC (petits fruits)<div class="info-rapport">idem précédent pour la catégorie petits fruits</div></li>
              <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQ90oAQNSCxBu7uaxmu_WhE" target="blank">check_PI_BIO_tout</a> : vérification cohérence BIO/PI mode de culture <-> OC (tout)<div class="info-rapport">idem précédent, toutes catégories confondues</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AS5VTTG75IpHkNgz6Sl0YO8" target="blank">check_PI_BIO_viti</a> : vérification cohérence BIO/PI mode de culture <-> OC (viticulture)<div class="info-rapport">idem précédent, pour la catégorie viticulture</div></li>
    </ul>
  </details>
  <details>
    <summary>OC</summary>
    <ul>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdLlug4juYdJkKD36KtIW94" target="blank">check_cotisations</a> : avec No. cotisation mais sans OC cotisation ; avec OC cotisation mais sans No cotisation ; prélèvement sans inscription ; inscription sans prélèvement<div class="info-rapport">vérifier la cohérence entre inscription, cotisation et prélèvement</div></li>
        <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AR2QdueY0ZBKvqKw5rKATcE" target="blank">check_exploit_sans_OC</a> : exploit. forme 1 ou 6 sans OC<div class="info-rapport">lister les exploitations de forme 1 ou 6 sans organisation de contrôle</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AatFwpaOuKRKj2_eljZ9Joo" target="blank">check_OC_arbo</a> : vérification cohérence cc <-> OC (arboriculture)<div class="info-rapport">vérifier la cohérence entre les codes cultures et l'OC pour la catégorie arboriculture</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AVaE9Hovht1PgiGI_rTHSsE" target="blank">check_OC_aromatiques</a> : vérification cohérence cc <-> OC (plantes aromatiques)<div class="info-rapport">idem précédent pour la catégorie plantes aromatiques</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQ4eSFJo7YBPkYkUW5HJspM" target="blank">check_OC_IFELV_mixte</a> :exploitations avec OC IFELV + autre OC hors ACAV<div class="info-rapport">vérifier les exploitations hors ACAV qui sont également IFELV</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AeunWVKsxkJMvlH6UZfQKm8" target="blank">check_OC_maraich</a> : vérification cohérence cc <-> OC (maraichage)<div class="info-rapport">idem précédent pour la catégorie maraichage</div></li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdOj_TqsHK9FqHrges5zYUY" target="blank">check_OC_ptsfruits</a> : vérification cohérence cc <-> OC (petits fruits)<div class="info-rapport">idem précédent pour la catégorie petits fruits</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AX22FoS_5vdJpU4naAovJCI" target="blank">check_OC_viti</a> : vérification cohérence cc <-> OC (viticulture)<div class="info-rapport">idem précédent pour la catégorie viticulture </div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AfNSDQZoWzlPgBPQNERwpcE" target="blank">check_ocBio_inscBio_surfBio</a> : vérification cohérence mode BIO, enreg. BIO <-> OC BIO <div class="info-rapport">vérifier la cohérence entre le mode des surfaces, l'inscription pour le Bio et les OC bio</div></li>
</ul>
  </details>
  <details>
    <summary>parcelles</summary>
    <ul>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWncw_Xje7JPmfivEtBRvq4" target="blank">check_parcelles_obsoletes_avec_surfaces</a> : surf. sur parc. PA NV / à traiter / supp.  / TC NV<div class="info-rapport">vérifier les parcelles qui ne sont plus valides et qui ont toujours des surfaces</div></li>
            <li><a href="" target="blank">doublons_parcelles_vf3</a> : liste parcelles à double<div class="info-rapport">liste des doublons de parcelles pour la mise à jour de la MO</div></li>
            <li><a href="" target="blank">doublons_parcelles_vf4</a> : liste parcelles à double - agrégé avec nombre de parcelles par clé<div class="info-rapport">liste des doublons de parcelles pour la mise à jour de la MO</div></li>
    </ul>
  </details>
  <details>
    <summary>redevances</summary>
    <ul>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AXyOxW7egc5PkaE1wh6URxs" target="blank">check_cmp_ratioProprio_surfaces_vs_parcelles_ccRedev</a> : ratio part propriétaire au niveau surface != ratio part propriétaire au niveau parcelle<div class="info-rapport">cohérence entre les parts propriétaires mises au niveau parcelle et celles mises au niveau surface</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATUpTc7z621JhxjvO92uQQ0" target="blank">check_cmp_ratioProprio_surfaces_vs_parcelles_ccRedev_sansViti</a> : idem, sans codes viti</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Ab5JFXWiIudDsx2VkQQzNaM" target="blank">check_cmp_ratioProprio_surfaces_vs_parcelles_ccRedev_viti</a> : idem, codes viti seulement</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ASzMeTWlhqRDkwNGye5kaeE" target="blank">check_parcelles_propriétaires_ccRedevance_v3_OK</a> : vérif. ratios propriétaires par parcelle ; Parcelles avec surf. cc. redevance sans info proprio<div class="info-rapport">vérification des ratios propriétaires et les parcelles avec code culture redevance sans info propriétaires</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYI1kjH0s4tJqMzvdg4jRVk" target="blank">check_parcelles_propriétaires_ccRedevance_v3_OK_sansViti</a> : idem, sans codes viti</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AalNIbmQbF1Lgv6WfeBkhx8" target="blank">check_parcelles_propriétaires_ccRedevance_v3_OK_viti</a> : idem, codes viti</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AefuWxzpJjNImmVMBJ63fLY" target="blank">check_propriétaires_non_valides</a> : parcelles/surfaces cc redev et propriétaire non valide<div class="info-rapport">liste des parcelles avec cc redevance et propriétaire non valide</div></li>
    </ul>
  </details>
    <details>
    <summary>surfaces</summary>
    <ul>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AaqjIb2LsLJPg.RZCkx15i8">check_animaux_paturages</a> : exploitations avec bétail sans pâturages ou avec pâturages sans animaux<div class="info-rapport">pour vérifier que les exploitations qui ont des pâturages ont des animaux (et vice versa)</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdbpKqXBTVdBkEGQs0B4UgQ">check_animaux_paturages_exploit_avec_UP</a> : vérification animaux et pâturages, en tenant compte des UP<div class="info-rapport">idem précédent, mais en prenant en compte les surfaces/animaux des UP</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYII2Tq2PWVIoKABMajS8Ew">check_animaux_paturages_v2</a> : avec filtres et données UP<div class="info-rapport">idem précédent, autre version</div> </li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUqbrIInzJlMhoHhbt0eCO0">check_cc_valides</a> : surfaces avec code culture non valides<div class="info-rapport">vérifier qu'il n'y ait pas de surfaces avec des codes culture obsolètes</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdSqiY.hXeFJpvu55fgLnYg">check_espèces_arbo</a> : surf. arbo avec espèce manquante<div class="info-rapport">surfaces avec un code arbo pour lesquelles il manque l'information "espèce"</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Acn4GrcVG21BnujD9O4Ez.g">check_pentes</a> : vérification somme surfaces pente<div class="info-rapport">vérifier que la somme des surfaces pente est égale à la surface exploitée</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Af63efMXG_JOg9v1vP11ASQ">check_surface_sans_flag_exploitée</a> : surf. sans le flag "exploité"<div class="info-rapport">vérifier les surfaces qui n'ont pas la coche "exploitée"</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUn5wayFttFCsP_OQNrejww">check_surface_viti</a> : différence surface exploitée <-> surface viti<div class="info-rapport">vérifier que les surfaces avec cc viti ont une surface exploitée qui est égale à la surface viti </div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUsJlGnx2iVImQ9j.A0MxBc">check_surfaces_930_nouvelles_perdues</a> : parcelles avec nouvelles surf. 930 ou qui n'ont plus de surf. 930 entre année1 et année2 <div class="info-rapport">vérifier que les surfaces estivage sont toujours présentes et ne sont pas mises en code SAU d'une année à l'autre</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AbBJT4jqa15HvkNuxsgZdKk">check_surfaces_arbo_arbres</a> : parcelles avec surfaces arbo et arbres HT <div class="info-rapport">liste des parcelles qui ont à la fois un cc arbo et un cc d'arbres haute-tige (peu plausible)</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdKPGpj6d7JOgrrDtYW5i.s">check_surfaces_maïs</a> : vérification surfaces maïs 2 années de suite<div class="info-rapport">vérifier les surfaces qui sont déclarées en maïs deux années de suite (obligation de rotation des cultures comme mesure de lutte contre la chrysomèle)</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AfnEYJCL.kxKgEq4k273QoE">check_surfaces_par_parcelle</a> : somme surf. exp. > surf. totale parcelle<div class="info-rapport">vérifier que la somme des surfaces exploitées d'une parcelle ne dépasse pas la surface totale de la parcelle</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZ3IuoL98FFKib4nSxDwiNY">check_surfaces_propriétaires</a> : somme surf. exploitée - somme surf. proprio<div class="info-rapport">vérifier que le total des surfaces exploitées est égal au total des surfaces propriétaires</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUDHuW5AH0BBuACGPrbH.Ck">check_surfaces_sans_pente</a> : surf. avec pente 12 (non valide) ; différence entre somme des surf. pente et surface exploitée <div class="info-rapport">vérification de la somme des surfaces pente et surface exploitée, incluant la vérification des surfaces pente 12 (obsolète)</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AS8xiUnr1RBMv9nh9REcvEg">check_surfaces_statut_epdir</a> : répartition des surfaces par statut pour les exploitations avec statut "à traiter"<div class="info-rapport">pour les exploitations pas encore taxées, répartition des surfaces par statut PA</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AaXerf6cB4xGvqjivTvy3no">check_surfaces_sur_parcsupp</a> : surfaces sur parcelles avec témoin de suppression<div class="info-rapport">surfaces encore présentes sur des parcelles marquées pour suppression, à enlever</div> </li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUWwmj_x69pOpHOzcHo2kgg">check_surfaces_totale_vs_exploitée</a> : surf. exploitée <-> surf. totale<div class="info-rapport">comparaison entre somme des surfaces exploitées et surface totale de la parcelle</div></li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AV6dUqdZr8FIk.6SPJw9_.8">check_surfaces_validées_avec_commentPC</a> : surf. avec commentaire PA mais n'ayant pas le statut "non validé"<div class="info-rapport">surfaces où il y a un commentaire PA mais qui ont quand même été validées</div> </li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AfGuXReWil5HrROvJKD.HB0">check_surfaces_variétés</a> : vérification surf. variété (variétés et comparaison avec surf. exploitée)<div class="info-rapport">pour vérifier que l la somme des surfaces variété est égale à la surface exploitée</div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AefWWtX6MoRJigx5Ye_Si6I">check_surfaces_viti_couverture_sol</a> : surf. exp. viti <-> couv. sol vigne<div class="info-rapport">cohérence entre la surf exp. avec cc viti et la couverture du sol SIT viti</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ARK8qIJaBExOs1uiDqzlCJc">check_surfaces_zones</a> : surf. avec cc SAU hors zones 31-54 et surf. avec cc 930/931 hors zone 61<div class="info-rapport">lister les surfaces avec cc SAU déclarées hors zone 31/41/51/52/53/54 (sans paiements directs) et les surfaces avec cc 930/931 hors  zone 61</div> </li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYnl9tt5txpOjkUU34lNs8E">check_surfexp_0</a> : surfaces avec surf. exp. = 0 et < 5<div class="info-rapport">surfaces avec surface exploitée trop petite pour être plausible</div></li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AS47fcivsxZBtI38ieYUTYQ">check_surfexp_ARB_ARU</a> : surfaces exploitées en ARU ou ARB, triées par surf. exp. décroissante des exploitations de forme 1,2,6<div class="info-rapport">permet de voir les surfaces qui ont le plus grand nombre de ARB ou ARU (plausibilité)</div></li>
    </ul>
  </details>
  <details>
    <summary>UP</summary>
    <ul>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYPE1ulE7u9CnEhBmj3E6No" target="blank">check_inscriptions_forme2</a> : vérification inscriptions de l'UP présentes dans l'exploitation parent<div class="info-rapport">permet de vérifier que l'exploitation parent a les inscriptions de l'UP, sinon il n'y a pas de paiement</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUbX6MgYUdlNhXjmJtajKCc" target="blank">check_OC_parents_enfants</a> : vérification OC de l'UP et OC de l'exploitation parent<div class="info-rapport">vérifier la cohérence des inscriptions OC de l'UP et du parent, notamment pour la planification des contrôles</div></li>
                              <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQn2PEcvF9ZNkaN9sOVU7gY" target="blank">check_surface_exploitée_des_formes2</a> : total surf. exp. des exploitations de forme 2<div class="info-rapport">permet de voir les exploitations de forme 2 qui n'ont pas de surface</div></li>
                  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AW1wI3NW9B5EoXVCr_nSoXA" target="blank">inscriptions_enfants_manquante_chez_parent</a> : vérification des inscriptions enfant chez parent<div class="info-rapport">liste des inscriptions de l'UP manquantes chez le parent</div></li>
    </ul>
  </details>
</details>

<details>
  <summary>
     <span class="titre-rouge">listes_données_SAP</span> : extraction des données SAP</summary>
  <details>
    <summary>autres</summary>
    <ul>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Aemnevkn9SJNkeFIjv.9rNE" target="blank">liste_BP_décédés</a> : exploitations de forme 1-2-6 avec BP décédé ; toutes les exploitations liées à un BP décédé </li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZb75_QyKLFKooTCi_LbF3U" target="blank">liste_charges_usuelle_effective</a> : liste charges usuelle et effective ; nombre d'alpages et nombre d'alpages par catégorie d'animaux</li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATpyesxpPWhAqcrayVuxIH8" target="blank">liste_indications_générales</a> : liste indications générales</li>      
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZ5RLm7mJpRDiR8k4i8QvKA" target="blank">liste_inscriptions</a> : liste des inscriptions ou demandes de contributions<div class="info-rapport">contrairement à la liste SAP, permet d'inclure les inscriptions/demandes de contribution des exploitations de forme 2</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AW5nZuYayJpHhm36EDS_AwE" target="blank">liste_inscriptions_indications</a> : liste complète inscriptions/demandes de contributions + indications générales</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWbAfzw5X.FCqZgBujdb3wU" target="blank">liste_inscriptions_SST_SRPA_bio</a> : inscription SST ou SRPA des exploitations Bio</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ARP0QqUlFLxGjFA7nzwBz9c" target="blank">liste_réductions</a> : liste des réductions</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZdZCR3dYF1LuAx_tQl1Un8" target="blank">liste_régions_district_commune</a> : liste des communes avec assignement districts et régions</li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWkLTl8IzXVLmY0fli6ijso" target="blank">liste_statut_marital</a> : statut marital des exploitants</li>
  </ul>
  </details>
    <details>
    <summary>exploitations</summary>
    <ul>

            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Ad414.IlBU9MtLTPY3RswKk" target="blank">liste_acomptes et paiements</a> : liste des ordres et montants onglet Acompte/Paiement<div class="info-rapport">permet d'avoir les montants de l'acompte et du paiement dans la même liste (contrairement à la liste SAP)</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATvdpI3M7fxLvWcS.LtKIxs" target="blank">liste_calcul BBS_exploitations_1-5-6</a> : flag BBS oui/non (tri décroissant sur flag)<div class="info-rapport">permet de vérifier que le BBS a bien tourné</div></li>
                        <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdC21E6faV9MoBCfaWQlXPo" target="blank">liste_cessions</a> : liste des cessions<div class="info-rapport">différents niveaux d'agrégation disponibles, avec filtre sur le type de poste (acompte/paiement)</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AW6FkUnlkptKrf9Xrwhf0PE" target="blank">liste_commentaire_exploitations_1-2-5-6</a> : liste des commentaires pour exploitations de forme 1, 2, 5 ou 6<div class="info-rapport">attention à vérifier que les commentaires ne sont pas tronqués</div></li>
                      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdpLs2tBUfdEh5qqOWsh7Ho" target="blank">liste_cotisations</a> : liste avec tous les champs des cotisations SAP</li>

                      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZsoJPV5C5FDgBuiWNPhLFs" target="blank">liste_écritures</a> : liste des écritures comptables<div class="info-rapport">différents niveaux d'agrégation disponibles, avec filtre sur le type de poste (acompte/paiement)</div></li>

            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUKfuVp9XnlEkk85MRBxrSk" target="blank">liste_exploitants_naissance_décès</a> : liste des exploitants ; 1er onglet = filtre sur année de naissance ; 2ème onglet = filtre sur date de décès ; 3ème onglet : exploitants des exploitations (tout)</li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZrmQj9lyLJAuo.zfIbGqrA" target="blank">liste_exploitations_cantonales</a> : liste des exploitations cantonales</li>
                  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATU2rG8Ov7JLq8PznMy9bKU" target="blank">liste_exploitations_cotisations_ACAV</a> : calcul cotisation ACAV liée aux surfaces (S10, S20, S30 et S99 uniquement) et prog. facultatifs</li>
         <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATU2rG8Ov7JLq8PznMy9bKU" target="blank">liste_exploitations_cotisations_ACAV_surfaces</a> : calcul cotisation ACAV liée aux surfaces (S10, S20, S30 et S99 uniquement) - y.c. UP</li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AX3lCmQG0TpFpH96Ttiwv4g" target="blank">liste_exploitations_cotisations_BVO</a> : liste surf. coti BVO</li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQ3O25JmrahNsQ5W0UCugzk" target="blank">liste_exploitations_exploitants</a> : liste des exploitations et exploitants avec coordonnées des exploitants</li>
                     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Abk8LCho_3dMh2jIc3ZFkBo" target="blank">liste_exploitations_localisation</a> : liste des exploitations avec nom exploitant, localisation, commune et district de l'exploitation</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Acj1kDohKeBCo02HMFdFrBU" target="blank">liste_exploitations_membres</a> : liste des exploitations et membres récursifs / TODO !!! ongoing </li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZy5WE0qT_5MpbI6O2bZry0" target="blank">liste_exploitations_parents_avec_forme</a> : liste exploitations enfant avec exploitations parent et enfants du parent, avec formes</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AT0z0I5IYDtPt5Yr_tqY.5U" target="blank">liste_exploitations_parents_enfants</a> : liste des exploitations et leur parent et enfant</li>
                     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ARwewPAuLgxMoXdDVvk7uYo" target="blank">liste_exploitations_parents_enfants_avecOC</a> : liste des UP avec OC de l'UP et OC de l'exploitation parent ; UP PI avec parent Bio ; UP Bio avec parent PI </li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZalIxDr7wNHlirtaSTDChk" target="blank">liste_forme1_avec_parent6</a> : liste des exploitations de forme 1 avec parent de forme 6 ; vérification des inscriptions</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYiClw27T15EpR4zIoKw.uI" target="blank">liste_forme2_avec_parent</a> : liste exploitations de forme 2 avec leur parent</li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AULMtHi47NxGmAX88FmcfXM" target="blank">liste_localisation_UP_avec_bétail</a> : liste exploitations de forme 2 avec leur exploitation parent et localisation ; comparaison bétail enfant - parent </li>
                     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWDG0zFSzCxJs2cC2rK7Xms" target="blank">liste_OC_toutes_exploitations</a> : liste des inscriptions/demande de contributions des organisations PER de toutes les exploitations <div class="info-rapport">y.c. forme 2 - qui n'apparait pas dans la liste SAP</div> </li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZh4lbWMSThKnFHNi7LR8D4" target="blank">liste_parent_UP_avec_loc</a> : liste UP avec parent et leur localisation</li>
                     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AX7udRCSfhFMlRDSbnsJNiI" target="blank">liste_statut_epdir_exploitations_1-2-6</a> : liste du statut ePDir des exploitations de forme 1-2-6</li>            
                     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AcEOmX4yVnBDq2OWclod128" target="blank">liste_UP_avec_loc_surfexp_animaux</a> : liste UP avec forme et localisation des parents et forme et localisation du parent ; total surfaces et total bétail des UP</li>
    </ul>
  </details>
  <details>
    <summary>parcelles</summary>
    <ul>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQMYjdKPKPdFn1bzP5iQtP0" target="blank">liste_parcelles_création</a> : liste avec commentaire parcelle, date de création et nom du créateur</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATxlZbnY1spDh38KFUH5wgU" target="blank">liste_propriétaires</a> : liste des propriétaires de parcelles</li>
 </ul>
  </details>
  <details>
    <summary>surfaces</summary>
    <ul>
 <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AW5Sej0dsxtGmjfsKUXMHJ4" target="blank">liste_couverture_sol</a> : comparaison surfaces exploitées et total SIT productif/improductif</li>
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWFqh23P2ohKtG3CJlxllhM" target="blank">liste_export_biodiversité</a> : liste surfaces biodiversité et réseau</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdmU_SVo3KZJiOEZ0H7jsVI" target="blank">liste_surf_réseau_nonvalidRR</a> : liste surfaces réseau non validées</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AZEaQkyqzRBGiJW2fNeUs0g" target="blank">liste_surfaces_attributs</a> : liste de toutes les surfaces avec attribut</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AaKmuq_wJXZDhoFxDkoCSOs" target="blank">liste_surfaces_attributsCTA</a> : liste de toutes les surfaces avec CTA<div class="info-rapport">liste des surfaces avec un attribut supplémentaire</div></li> 
  <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AW7V_qo1Hy1JrCLxKNYyIIw" target="blank">liste_surfaces_contributions_v2</a> : liste des contributions Pdir calculées par surface (lent à l'ouverture !)</li> 
 <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AfOP0_AqyipAuE2OP.P9MxY" target="blank">liste_surfaces_HER_ARF_hors_BCE</a> : liste des surfaces HER ou ARF "effectives" (qui n'ont pas BCE)<div class="info-rapport">la contribution HER ou ARF n'est pas calculée pour les surfaces ayant BCE</div></li>
 <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AYAc5.Wzg5JBno7ahnUeFEs" target="blank">liste_surfaces_non_exploitees</a> : liste des surfaces sans le flag "exploitée"</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AaBv7pTsP.FHryOHRLYFUG8" target="blank">liste_surfaces_non_valides</a> : liste des surfaces avec exploitation "non validées" par PA OU sur parcelles "non validées" ou sur parcelles  marquées pour supp. OU Cultivat = N<div class="info-rapport">surfaces pour lesquelles les contributions en sont pas versées</div></li>
            <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ASZQPllczsBPkWMhtR9eP5M" target="blank">liste_surfaces_nonarbo_avec_espece</a> : liste des surfaces hors cc arbo avec variétés fruitières</li>
 <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AdfpWHGKI6lFnlaT4_a7kE8" target="blank">liste_surfaces_zàb</a> : surfaces avec le flag ZàB2014 ; surfaces avec le flag Bauzn</li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AeTA09kmCSpPgpAXqq2iXwA" target="blank">surfaces_compensation_horsCE</a> : données part min. de SPB pour exploit. hors CE<div class="info-rapport">vérifier si la part minimale SPB sur l'exploitation est atteinte</div></li>
<li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AX3qcKMc2OpAoej5l.7oDiA" target="blank">surfaces_compensation_CE</a> : données part min. de SPB pour exploit. dans CE<div class="info-rapport">idem, mais pour les membres de communautés PER</div></li>
    </ul>
  </details>
</details>
<details>
  <summary>
     <span class="titre-rouge">OArbo</span> : rapports pour l'OArbo</summary>
  <ul>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATXyaF5VHSBFtP0SqGDA9h8" target="blank">liste_surfaces_feubact</a> : liste des surfaces concernées par le feu bactérien<div class="info-rapport">cc 702,703,731-coings</div></li>
       <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AbH4AOLzJyRHjJH_HtZttck" target="blank">liste_surfaces_variétés_arbo</a> : liste des surfaces arbo<div class="info-rapport">équivalent de la liste SAP ; contrairement à la liste SAP, elle inclut les surfaces avec cc arbo pour lesquelles il manque une surface variété</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AXLfZYQd57BFmdy2AYl6KZM" target="blank">vérifications_surfaces_variétés_arbo</a> : vérification des données arbo<div class="info-rapport">vérifier que les surfaces avec cc arbo sont renseignées pour les espèces et les variétés</div></li>
  </ul>
</details>
<details>
  <summary>
     <span class="titre-rouge">OAS</span> : rapports pour l'OAS</summary>
  <ul>
     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AafJXo1tP31HhIZcliJ4rCE" target="blank">liste_surfaces_avec_UMOS_2025</a> : vérification des données arbo<div class="info-rapport">liste de surfaces pour un n°OFS et avec les UMOS exploitation (fichier BBS)</div></li>
    <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AR4OAHWkcilHpQKoTKQAcXI" target="blank">liste_surfaces_OAS</a> : exemple de liste de surfaces pour un n°OFS donné<div class="info-rapport">pour démo à l'OAS</div></li>
  </ul>
</details>
<details>
  <summary>
     <span class="titre-rouge">OEA</span> : rapports pour l'OEA</summary>
    <ul>
     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AeQ1gSuwoqVNuiN9S60t0fY" target="blank">liste_animaux</a> : exemple de liste avec les données animaux <div class="info-rapport">pour démo à l'OEA</div></li>
           <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AVBRdVtzuulKoFkvaBrb058" target="blank">liste_surfaces_OFS</a> : exemple de liste de surfaces pour un n°OFS donné<div class="info-rapport">pour démo à l'OEA</div></li>
  </ul>
</details>
<details>
  <summary>
     <span class="titre-rouge">OViti</span> : rapports pour l'OViti</summary>
    <ul>
     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AV1VZzjmC11ImeJvOMuK7XY" target="blank">controle_surfaces_viti</a> : vérification de la somme surface variété viti et surf. viti avec la surface exploitée</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Af5TstYmnI5FskhnfBF.bKw" target="blank">liste_programmes_SP</a> : surfaces avec un attribut programme SP<div class="info-rapport">avec agrégation exploitation et commune</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=ATfZML3iP5FMlwsbDCIzaN0" target="blank">liste_programmes_SP_PDir_2025</a> : surfaces avec un attribut programme SP 2025<div class="info-rapport">liste définitive des surfaces ayant reçu contribution SP (comparaison BBS)</div></li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AXhfSlxXkNpEtCQUoF12I8o" target="blank">liste_surfaces_viti_OFS</a> : liste des surfaces 701/717 pour un numéro OFS donnéé<div class="info-rapport">pour démo à l'OViti</div></li>
  </ul>
</details>
<details>
  <summary>
     <span class="titre-rouge">SCC</span> : rapports pour l'OPDir-SCC</summary>
    <ul>
     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUFcrUyv.VpLre7GjzL69Hg" target="blank">liste_surfaces_supplément_céréales</a> : liste des surfaces au bénéfice du supplément céréales</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=Ab_cJwSEA9ZKtDkMpgiQkTI" target="blank">statut_des_onglets</a> : monitoring du statut des onglets exploitation</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AUNb8l5PsQFCndq1e6Rlxq8" target="blank">validation_epdir</a> : monitoring des validations ePDir</li>
  </ul>
</details>
<details>
  <summary>
     <span class="titre-rouge">Admin</span> : suivi des droits et utilisations des rapports</summary>
    <ul>
     <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AQxqDMXrIYFEutFKNSuhyik" target="blank">Cockpit technique</a> : droits d'accès</li>
      <li><a href="https://bi.vs.ch/BOE/OpenDocument/opendoc/openDocument.jsp?sIDType=CUID&iDocID=AWRV1_v6EwtAo.kUBhmqjp4" target="blank">Cockpit audit</a> : utilisateurs et consultations</li>
  </ul>
</details>

</div>
