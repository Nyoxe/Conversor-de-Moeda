# Currency Converter (Conversor de Moedas)

A simple, framework-free web app scaffold for converting amounts from Brazilian Real (BRL) to other currencies. The UI is written in Portuguese (pt-BR). At present, the JavaScript (`script.js`) and styles (`style.css`) are empty, providing a clean starting point.

## Table of contents
- Overview
- Project structure
- Public surface (components and IDs)
- Running locally
- Example JavaScript implementation and usage
- Extending the app (exposing a public API)
- Accessibility and i18n

## Overview
This project provides the basic HTML for a currency converter:
- Enter a value in BRL
- Select a target currency (USD, EUR, BTC)
- Click Convert to display the result

You can implement the behavior in `script.js` and styles in `style.css`.

## Project structure
```
/workspace
├── index.html   # UI markup (pt-BR)
├── script.js    # Add conversion logic here (empty)
└── style.css    # Add styles here (empty)
```

## Public surface (components and IDs)
These DOM elements form the public UI surface and are intended for scripting:

- `input#valor` (type="number")
  - Purpose: Enter the amount in BRL to convert
  - Placeholder: "Ex: 100"
- `select#moeda`
  - Purpose: Choose the destination currency
  - Options: `USD` (Dólar), `EUR` (Euro), `BTC` (Bitcoin)
- `button#converter`
  - Purpose: Trigger the conversion
- `div#resultado`
  - Purpose: Display the conversion result

Note: There are currently no exported JavaScript functions or modules. The public surface is purely the DOM above.

## Running locally
Open `index.html` directly in your browser, or start a simple static server:

```bash
# Python 3
python3 -m http.server 5173
# then open http://localhost:5173
```

## Example JavaScript implementation and usage
The snippet below shows one way to implement conversion logic. Paste it into `script.js`.

```js
// Example: simple conversion with fixed sample rates
(function () {
  const BRL_TO = {
    USD: 0.19, // sample rate
    EUR: 0.18, // sample rate
    BTC: 0.000003, // sample rate
  };

  function formatCurrency(amount, currency) {
    if (currency === 'BTC') {
      return amount.toFixed(8) + ' BTC';
    }
    return new Intl.NumberFormat('pt-BR', { style: 'currency', currency }).format(amount);
  }

  function convertCurrency(brlAmount, targetCurrency) {
    if (typeof brlAmount !== 'number' || Number.isNaN(brlAmount)) {
      throw new Error('Valor inválido para conversão.');
    }
    const rate = BRL_TO[targetCurrency];
    if (!rate) {
      throw new Error('Moeda de destino não suportada.');
    }
    return brlAmount * rate;
  }

  // Wire up UI
  const inputValor = document.getElementById('valor');
  const selectMoeda = document.getElementById('moeda');
  const btnConverter = document.getElementById('converter');
  const divResultado = document.getElementById('resultado');

  btnConverter.addEventListener('click', () => {
    const valor = Number(inputValor.value);
    const moeda = selectMoeda.value;

    try {
      const convertido = convertCurrency(valor, moeda);
      divResultado.textContent = formatCurrency(convertido, moeda);
    } catch (err) {
      divResultado.textContent = err.message;
    }
  });

  // (Optional) Expose helpers for console usage
  window.convertCurrency = convertCurrency;
  window.formatCurrency = formatCurrency;
})();
```

### Usage examples
After adding the code above, you can:

- From the UI: type `100`, choose `USD`, click "Converter" → see result in `#resultado`.
- From the console:
  ```js
  // Convert 100 BRL to USD
  window.convertCurrency(100, 'USD');
  // Format 123.45 in EUR
  window.formatCurrency(123.45, 'EUR');
  ```

## Extending the app (exposing a public API)
If you want a more formal public API surface (e.g., to integrate in other pages), you can attach namespaced functions on `window`:

```js
window.Moeda = {
  convert: window.convertCurrency,
  format: window.formatCurrency,
};
```

Then consumers can call:

```js
window.Moeda.convert(50, 'EUR');
```

If you switch to ES modules, you could instead export functions from `script.js` and load via `<script type="module" src="script.js"></script>`.

## Accessibility and i18n
- Labels are associated to inputs via `for`/`id`.
- Language is set to `pt-BR` in `index.html`.
- Consider adding `aria-live="polite"` to `#resultado` so screen readers announce updates:

```html
<div id="resultado" aria-live="polite"></div>
```

---

There are currently no official exported JavaScript APIs; the examples above illustrate a recommended approach to implement and expose them if needed.