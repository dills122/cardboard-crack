# Cardboard Crack

Upload a soccer card checklist PDF, browse the parsed cards and export the checklist as JSON.

## Run locally

Use Node.js 20 or newer and [Rush](https://rushjs.io/). From a terminal, run the following commands.

```sh
git clone https://github.com/dills122/cardboard-crack.git
cd cardboard-crack
rush update
cd apps/front-end
rushx start
```

Open [localhost:4200](http://localhost:4200/). To build the frontend, run `rushx build` from `apps/front-end`.

## Screenshots

![PDF parsing view](assets/parsing-view-updated.png)

![Parsed checklist](assets/partial-list-view.png)

## Technologies used

- **Framework**: [Angular](https://angular.io/)
- **UI Components**: [PrimeNG](https://primeng.org/)
- **Styling**: Tailwind CSS
- **PDF Rendering**: [PDF.js](https://mozilla.github.io/pdf.js/)
- **Ace Editor**: [Ace](https://ace.c9.io/)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
