# Moja-strona
 proste drobiazgi
document.getElementById('year').textContent = new Date().getFullYear();

// przykładowy zapis email (lokalny, bez backendu) -- sugerowane: użyj form service (Mailchimp, Buttondown)
if(!localStorage.getItem('subscribers')) localStorage.setItem('subscribers', JSON.stringify([]));
function subscribe(email){
  const subs = JSON.parse(localStorage.getItem('subscribers'));
  subs.push({email: email, date: (new Date()).toISOString()});
  localStorage.setItem('subscribers', JSON.stringify(subs));
  alert('Dziękuję — sprawdź skrzynkę (to lokalny demo)');
}
window.subscribe = subscribe;