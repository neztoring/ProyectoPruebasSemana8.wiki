
***
# Generalidades
***


- A continuación de describen las estrategias de generación de datos

- Para la implementación de los escenarios de prueba se utilizó la herramienta Playwright y el lenguaje TypeScript

- Para la generación del código de los escenarios de pruebas nos apoyamos en la funcionalidad de Record and Replay que trae la herramienta Playwright

***
# Generación Datos Aleartorio - Faker
***

**- Descripción**: Para la aplicación de esta estrategia en el proyecto, en la codificación de los escenarios de prueba se utilizó la libreria **faker** de **npm** la cual genera data fake que puede ser usada para Unit Testing y E2E testing para el llenado de formulario.

**- Implementación**: En la codificación de los test en los campos input de los formularios involucrados en el escenario se utiliza la librería faker para la generación de los datos de forma aleatoria 



``` typescript
test('PAGE01. Titulo no puede ser mayor a 255 caracteres',async ({page}) => {
  
  await page.goto(GhostURL);
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('jamie@example.com').fill(USERNAME);
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('•••••••••••••••').fill(PASSWORD);
  await page.waitForTimeout(2000);
  await page.getByRole('button', { name: 'Sign in →' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('link', { name: '.page_svg__a{fill:none;stroke:currentColor;stroke-linecap:round;stroke-linejoin:round;stroke-width:1.5px} Pages' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('button', { name: 'All pages' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('option', { name: 'Published pages' }).click();
  await page.waitForTimeout(2000);
  await page.locator('.pages-list >li:nth-child(2)').click();
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('Page title').fill(faker.datatype.string(256));
  await page.waitForTimeout(2000);
  await page.locator('.gh-editor-save-trigger').click();
  const error = page.getByText('Update failed: Title cannot be longer than 255 characters.');
  expect(error).toBeVisible
  page.close();
});
```

***
# Generación Datos A priori- Mockaroo
***

**- Descripción**: Para la aplicación de esta estrategia en el proyecto, en la codificación de los escenarios de prueba se utilizaron arhivos .json genrados con la herramienta Mockaroo la cual genera data fake relacionada y que puede ser usada para Unit Testing y E2E testing para el llenado de formulario.

**- Implementación**: En la codificación de los test en los campos input de los formularios involucrados en el escenario se llenaron utilizando el archivo .json generado a través de la heramienta Mockaroo.



``` typescript
import { USERNAME, PASSWORD,GhostURL } from '../../properties.json';
import { test, expect } from '@playwright/test';
import data from '../../schema/schema_page.json';

test('PAGE01. Titulo no puede ser mayor a 255 caracteres',async ({page}) => {
  
  const dataPage=data[Math.floor(Math.random() * (99 - 0 + 1) +0)];
  await page.goto(GhostURL);
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('jamie@example.com').fill(USERNAME);
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('•••••••••••••••').fill(PASSWORD);
  await page.waitForTimeout(2000);
  await page.getByRole('button', { name: 'Sign in →' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('link', { name: '.page_svg__a{fill:none;stroke:currentColor;stroke-linecap:round;stroke-linejoin:round;stroke-width:1.5px} Pages' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('button', { name: 'All pages' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('option', { name: 'Published pages' }).click();
  await page.waitForTimeout(2000);
  await page.locator('.pages-list >li:nth-child(2)').click();
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('Page title').fill(dataPage.page_title_error);
  await page.waitForTimeout(2000);
  await page.locator('.gh-editor-save-trigger').click();
  const error = page.getByText('Update failed: Title cannot be longer than 255 characters.');
  expect(error).toBeVisible
  page.close();
});
```
* La variable **dataTag** se llena con el contenido del archivo **schema_users_tags.json** y se selecciona un elemento del arreglo de forma aleatorio. Este elemento contiene los datos relacionados generados para el Login y Tags.




**- Escenarios de prueba**:
En el [Listado Escenarios de Prueba](Listado-de-Escenarios-de-Prueba) los escenarios que implementan esta estrategia se identifican por los valores **A priori** y **Mockaroo** en las columnas Estrategia y Herramienta respectivamente

**- Data Generada**


![image](https://user-images.githubusercontent.com/39011208/204145169-f6af992b-316f-4e30-87c4-fd7782d73984.png)
![image](https://user-images.githubusercontent.com/39011208/204145201-4243eb4a-a290-4acb-b724-e8f33fd7a011.png)

***
# Generación Datos pseduoaleatorio- Mockaroo
***

**- Descripción**: Para la aplicación de esta estrategia en el proyecto, en la codificación de los escenarios de prueba se utiliza el llamado a un API de Mockaroo la cual genera data fake relacionada en cada petición realizada y que puede ser usada para Unit Testing y E2E testing en el llenado de formulario.

**- Implementación**: En la codificación de los test en los campos input de los formularios involucrados en el escenario se llenaron realizando un request al API de Mockaroo la cual retorna un array de registros de tipo json.



``` typescript
import { USERNAME, PASSWORD,GhostURL, URL_PSEUDO_PAGES } from '../../properties.json';
import { test, expect, request } from '@playwright/test';


test('PAGE01. Titulo no puede ser mayor a 255 caracteres',async ({page, request}) => {

  const response = await request.get(URL_PSEUDO_PAGES);
  let dataSpseudo= JSON.parse(await response.text());

  const dataPage=dataSpseudo[Math.floor(Math.random() * (99 - 0 + 1) +0)];
  await page.goto(GhostURL);
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('jamie@example.com').fill(USERNAME);
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('•••••••••••••••').fill(PASSWORD);
  await page.waitForTimeout(2000);
  await page.getByRole('button', { name: 'Sign in →' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('link', { name: '.page_svg__a{fill:none;stroke:currentColor;stroke-linecap:round;stroke-linejoin:round;stroke-width:1.5px} Pages' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('button', { name: 'All pages' }).click();
  await page.waitForTimeout(2000);
  await page.getByRole('option', { name: 'Published pages' }).click();
  await page.waitForTimeout(2000);
  await page.locator('.pages-list >li:nth-child(2)').click();
  await page.waitForTimeout(2000);
  await page.getByPlaceholder('Page title').fill(dataPage.page_title_error);
  await page.waitForTimeout(2000);
  await page.locator('.gh-editor-save-trigger').click();
  const error = page.getByText('Update failed: Title cannot be longer than 255 characters.');
  expect(error).toBeVisible
  page.close();
});
```


**- API en Mockaroo**

- Para Page

![image](https://user-images.githubusercontent.com/39011208/204145169-f6af992b-316f-4e30-87c4-fd7782d73984.png)

![image](https://user-images.githubusercontent.com/39011208/204145519-0563cc04-87b4-4d5b-91ed-3fe3d0a9cde1.png)
* Esta es la info de la API expuesta y se generan 100 elementos en cada request.

![image](https://user-images.githubusercontent.com/39011208/204145572-4a0d4315-dffd-4a2c-ba59-2775981c7259.png)


