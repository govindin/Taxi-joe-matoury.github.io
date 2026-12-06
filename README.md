# Taxi-joe-matoury.github.io
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Taxi Joe Matoury – Réservation de course</title>
<meta name="description" content="Réservez votre course de taxi en quelques secondes : départ, arrivée, date et heure.">
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🚕</text></svg>">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;600;800&display=swap" rel="stylesheet">
<style>
  :root {
    --fond: #EEF1F4;
    --encre: #14212E;
    --jaune: #F2B705;
    --vert: #1F7A53;
    --trait: #C9D1D9;
    --blanc: #FFFFFF;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: "Archivo", system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
    background: var(--fond);
    color: var(--encre);
    line-height: 1.5;
  }
  .bandeau {
    background: var(--encre);
    color: var(--blanc);
    border-bottom: 6px solid var(--jaune);
  }
  .bandeau-in {
    max-width: 720px; margin: 0 auto; padding: 14px 20px;
    display: flex; justify-content: space-between; align-items: center; gap: 12px;
  }
  .marque { font-weight: 800; font-size: 1.1rem; }
  .appel {
    background: var(--jaune); color: var(--encre);
    padding: 10px 16px; border-radius: 6px;
    font-weight: 800; text-decoration: none; white-space: nowrap;
  }
  main { max-width: 720px; margin: 0 auto; padding: 32px 20px 56px; }
  h1 { font-size: clamp(2rem, 7vw, 3.2rem); line-height: 1.05; margin: 0 0 10px; font-weight: 800; }
  .intro { margin: 0 0 28px; max-width: 52ch; }
  form {
    background: var(--blanc);
    border: 2px solid var(--encre);
    border-radius: 10px;
    padding: 22px;
    display: grid; gap: 16px;
  }
  .duo { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  label { display: grid; gap: 6px; font-weight: 600; font-size: .95rem; }
  input, select, textarea {
    font: inherit; padding: 12px; border: 1.5px solid var(--trait);
    border-radius: 6px; background: var(--blanc); color: var(--encre); width: 100%;
  }
  input:focus-visible, select:focus-visible, textarea:focus-visible, button:focus-visible, a:focus-visible {
    outline: 3px solid var(--jaune); outline-offset: 2px; border-color: var(--encre);
  }
  .envoi { display: grid; gap: 10px; margin-top: 4px; }
  button {
    font: inherit; font-weight: 800; padding: 14px 18px; border-radius: 6px;
    border: 2px solid var(--encre); cursor: pointer;
  }
  .wa { background: var(--vert); color: var(--blanc); border-color: var(--vert); }
  .mail { background: var(--blanc); color: var(--encre); }
  .aide { font-size: .9rem; margin: 0; color: #46586A; }
  .infos { margin-top: 32px; display: grid; gap: 6px; }
  .infos h2 { font-size: 1.15rem; margin: 0 0 4px; }
  .infos p { margin: 0; }
  footer { max-width: 720px; margin: 0 auto; padding: 0 20px 40px; font-size: .85rem; color: #46586A; }
  @media (max-width: 520px) { .duo { grid-template-columns: 1fr; } }
</style>
</head>
<body>

<header class="bandeau">
  <div class="bandeau-in">
    <span class="marque">Taxi [Ton nom]</span>
    <a class="appel" id="lien-appel" href="tel:+594694402569">Appeler</a>
  </div>
</header>

<main>
  <h1>Réservez votre taxi</h1>
  <p class="intro">Indiquez votre trajet, je vous confirme la course par message ou par téléphone.</p>

  <form id="resa" novalidate>
    <label>Nom
      <input name="nom" autocomplete="name" required>
    </label>
    <label>Téléphone
      <input name="tel" type="tel" autocomplete="tel" inputmode="tel" required>
    </label>
    <label>Adresse de départ
      <input name="depart" autocomplete="street-address" required>
    </label>
    <label>Adresse d’arrivée
      <input name="arrivee" required>
    </label>
    <div class="duo">
      <label>Date
        <input name="date" type="date" id="date" required>
      </label>
      <label>Heure
        <input name="heure" type="time" required>
      </label>
    </div>
    <div class="duo">
      <label>Passagers
        <select name="pax">
          <option>1</option><option>2</option><option>3</option><option>4</option>
        </select>
      </label>
      <label>Bagages
        <select name="bagages">
          <option>Aucun</option><option>1 à 2</option><option>3 ou plus</option>
        </select>
      </label>
    </div>
    <label>Précisions (facultatif)
      <textarea name="note" rows="2" placeholder="Siège enfant, numéro de vol, code d’accès…"></textarea>
    </label>

    <div class="envoi">
      <button type="button" class="wa" id="btn-wa">Envoyer par WhatsApp</button>
      <button type="button" class="mail" id="btn-mail">Envoyer par e-mail</button>
      <p class="aide">Votre demande s’ouvre dans votre application, prête à envoyer. La course est confirmée après ma réponse.</p>
    </div>
  </form>

  <section class="infos">
    <h2>Infos pratiques</h2>
    <p>Zone : [Ville et alentours]</p>
    <p>Disponibilité : [jours et horaires]</p>
    <p>Paiement : [carte bancaire, espèces]</p>
  </section>
</main>

<footer>
  Taxi Joe Matoury – SIRET 530 553 775 00046 – Autorisation de stationnement n°018, Matoury
</footer>

<script>
  // ====== À MODIFIER ======
  const NOM = "Taxi Joe Matoury";
  const TEL_AFFICHE = "+594694402569";    // pour le bouton Appeler
  const WHATSAPP = "0694402569";        // numéro au format international, sans + ni espaces
  const EMAIL = "taxi.joe.govindin11@gmail.com";
  // ========================

  document.getElementById("lien-appel").href = "tel:" + TEL_AFFICHE;
  const form = document.getElementById("resa");
  document.getElementById("date").min = new Date().toISOString().slice(0, 10);

  function message() {
    const d = new FormData(form);
    const date = new Date(d.get("date")).toLocaleDateString("fr-FR", { weekday: "long", day: "numeric", month: "long" });
    return [
      "Bonjour, je souhaite réserver une course :",
      "Nom : " + d.get("nom"),
      "Téléphone : " + d.get("tel"),
      "Départ : " + d.get("depart"),
      "Arrivée : " + d.get("arrivee"),
      "Le " + date + " à " + d.get("heure"),
      "Passagers : " + d.get("pax") + " – Bagages : " + d.get("bagages"),
      d.get("note") ? "Précisions : " + d.get("note") : ""
    ].filter(Boolean).join("\n");
  }

  document.getElementById("btn-wa").addEventListener("click", function () {
    if (!form.reportValidity()) return;
    window.open("https://wa.me/" + WHATSAPP + "?text=" + encodeURIComponent(message()), "_blank", "noopener");
  });

  document.getElementById("btn-mail").addEventListener("click", function () {
    if (!form.reportValidity()) return;
    location.href = "mailto:" + EMAIL + "?subject=" + encodeURIComponent("Réservation taxi") + "&body=" + encodeURIComponent(message());
  });
</script>
</body>
</html>
