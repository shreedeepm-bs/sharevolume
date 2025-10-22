# Company Shares Outstanding Dashboard

This is a single-page application built with HTML, Tailwind CSS, and JavaScript, designed to display the maximum and minimum common stock shares outstanding for a given company, fetched from the SEC EDGAR API.

## Features

*   **Dynamic Data Fetching**: Retrieves `EntityCommonStockSharesOutstanding` data for a specified CIK from the SEC API.
*   **Responsive Design**: Utilizes Tailwind CSS for a clean and responsive user interface across various devices.
*   **Max/Min Shares Display**: Clearly highlights the highest and lowest shares outstanding figures along with their fiscal years, filtered for data after 2020.
*   **CIK Parameter Support**: Allows users to view data for different companies by providing a CIK in the URL query parameter (e.g., `index.html?CIK=0001018724`).
*   **Error Handling**: Basic error handling for API fetch failures or missing data.

## Getting Started

To run this application, simply open the `index.html` file in your web browser. No special server setup is required as all assets are self-contained (except for the Tailwind CSS CDN and SEC API calls).

### Default CIK (Chubb Limited)

By default, the application loads data for **Chubb Limited (CIK: 0000896159)**.

### Viewing Data for Other Companies

To view shares outstanding data for a different company, append a `?CIK=` query parameter to the URL in your browser's address bar, followed by the 10-digit CIK of the company.

**Example:**
`file:///path/to/your/index.html?CIK=0001018724` (for Apple Inc.)

*Note: Ensure the CIK is a 10-digit number. Leading zeros are important.*

## Data Source

The application fetches data directly from the [SEC EDGAR API](https://www.sec.gov/edgar/sec-api-documentation). A descriptive `User-Agent` is used for compliance with SEC guidance.

## Development Notes

*   **Tailwind CSS**: Integrated via CDN for simplicity.
*   **JavaScript**: Handles API calls, data processing, and DOM updates.
*   **CORS Policy**: Direct client-side fetching from the SEC API may sometimes encounter CORS issues depending on the browser and network environment. For robust production deployment, a server-side proxy is recommended. The current implementation assumes direct fetching is permissible or handles it as best as possible.

## License

This project is open-source and available under the MIT License. See the `LICENSE` file for more details.