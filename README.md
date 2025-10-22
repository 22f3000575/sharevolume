# SEC Share Data Viewer

This is a single-file, responsive HTML application built with Tailwind CSS that fetches and displays outstanding common stock shares data for companies from the SEC EDGAR API. It highlights the maximum and minimum reported share counts for recent years.

## Features

- **Dynamic Data Fetching**: Retrieves `EntityCommonStockSharesOutstanding` data for a specified CIK from the SEC EDGAR API.
- **Responsive Design**: Built with Tailwind CSS for a modern and mobile-friendly user interface.
- **Max/Min Share Highlights**: Clearly displays the highest and lowest outstanding share values and their corresponding fiscal years (FY > 2020).
- **URL Parameter CIK Support**: Load data for any 10-digit CIK by appending `?CIK=<your_cik>` to the URL. The page updates dynamically without a full reload.

## How to Use

1. **Open `index.html`**: Simply open the `index.html` file in your web browser. By default, it will display data for Aon plc (CIK 0000315293).

2. **View Data for Other Companies**: To view data for a different company, append a CIK to the URL as a query parameter.
   - Example for Aon plc: `file:///path/to/index.html` or `http://localhost/index.html`
   - Example for another CIK (e.g., Apple Inc., CIK 0000320193): `file:///path/to/index.html?CIK=0000320193`

## Technical Details

- **HTML**: Single-file `index.html` with inline JavaScript.
- **CSS**: Tailwind CSS (CDN) for styling.
- **JavaScript**: Fetches data, processes it, and updates the DOM. It uses a CORS proxy (`https://api.allorigins.win/raw?url=`) to bypass cross-origin restrictions for the SEC API.
- **SEC API**: Consumes the `companyconcept` endpoint for `dei/EntityCommonStockSharesOutstanding`.

### Important Note on User-Agent

The SEC EDGAR API guidance requests a descriptive `User-Agent` header for requests. Due to browser security restrictions, client-side JavaScript cannot directly set this header for `fetch` requests. When using a CORS proxy, the `User-Agent` presented to the SEC API will be that of the proxy server, not the client's. For server-side applications or dedicated proxies, setting a custom `User-Agent` would be feasible.