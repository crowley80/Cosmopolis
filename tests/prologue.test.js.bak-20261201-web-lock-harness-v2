'use strict';

const test = require('node:test');
const assert = require('node:assert/strict');
const fs = require('node:fs');
const vm = require('node:vm');

function createHarness(options = {}) {
    const values = new Map();
    if (options.introSeen) values.set('athun_intro_seen_v1', '1');
    const localStorage = {
        getItem(key) { return values.has(key) ? values.get(key) : null; },
        setItem(key, value) { values.set(String(key), String(value)); }
    };
    const app = {
        innerHTML: '',
        classList: { toggle() {} }
    };
    const body = { classList: { toggle() {} } };
    let continueHandler = null;
    const continueButton = {
        addEventListener(event, handler) {
            if (event === 'click') continueHandler = handler;
        }
    };
    const document = {
        body,
        getElementById(id) {
            if (id === 'app') return app;
            if (id === 'continueFromPrologue') return continueButton;
            return null;
        },
        addEventListener() {}
    };
    const context = {
        document,
        window: {},
        localStorage,
        Save: {
            list: () => options.saves || [],
            getIndex: () => ({ saves: options.saves || [] }),
            claimSessionLock: async () => options.sessionLock || ({ supported: false, acquired: true })
        },
        console,
        Date,
        alert() {}
    };
    let source = fs.readFileSync(require.resolve('../app/js/app.js'), 'utf8');
    source = source.replace(
        "document.addEventListener('DOMContentLoaded', () => Athun.init());",
        'window.__Athun = Athun;'
    );
    vm.runInNewContext(source, context);
    return {
        Athun: context.window.__Athun,
        app,
        localStorage,
        continue: () => continueHandler && continueHandler()
    };
}

test('presenta el prólogo aprobado y registra que ya se mostró al continuar', () => {
    const harness = createHarness();
    // Esta prueba verifica el prólogo; la composición secundaria se valida por separado.
    harness.Athun.prepareSecondaryLayout = () => {};
    let formShown = 0;
    harness.Athun.showForm = () => { formShown += 1; };

    harness.Athun.showPrologue();

    assert.match(harness.app.innerHTML, /Athun no fue hallado en una torre de alta hechicería/);
    assert.match(harness.app.innerHTML, /sardina rancia/);
    assert.match(harness.app.innerHTML, /cuántas veces mueras en el intento/);

    harness.continue();
    assert.equal(harness.localStorage.getItem('athun_intro_seen_v1'), '1');
    assert.equal(formShown, 1);
});

test('solo muestra el prólogo en una instalación nueva y lo omite si ya hay partidas', async () => {
    const fresh = createHarness();
    let freshPrologue = 0;
    fresh.Athun.showPrologue = () => { freshPrologue += 1; };
    fresh.Athun.showForm = () => {};
    await fresh.Athun.init();
    assert.equal(freshPrologue, 1);

    const returning = createHarness({ introSeen: true });
    let returningForm = 0;
    returning.Athun.showForm = () => { returningForm += 1; };
    returning.Athun.showPrologue = () => { throw new Error('No debe repetirse el prólogo'); };
    await returning.Athun.init();
    assert.equal(returningForm, 1);

    const existing = createHarness({ saves: [{ id: 'legacy-save' }] });
    let selectionShown = 0;
    existing.Athun.showSaveSelection = () => { selectionShown += 1; };
    existing.Athun.showPrologue = () => { throw new Error('No debe mostrarse a una instalación existente'); };
    await existing.Athun.init();
    assert.equal(selectionShown, 1);
});


test('bloquea la interfaz si otra pestaña ya mantiene la sesión de Athun', async () => {
    const harness = createHarness({
        sessionLock: { supported: true, acquired: false }
    });

    await harness.Athun.init();

    assert.match(harness.app.innerHTML, /Athun ya está abierto en otra pestaña/);
    assert.match(harness.app.innerHTML, /Cierra la otra pestaña y vuelve a cargar esta página/);
});


test('bloquea la interfaz si el navegador no ofrece Web Locks', async () => {
    const harness = createHarness({
        sessionLock: { supported: false, acquired: false }
    });

    await harness.Athun.init();

    assert.match(harness.app.innerHTML, /El navegador no puede proteger la partida/);
    assert.match(harness.app.innerHTML, /Actualiza Chrome para continuar con una sesión segura/);
});
