'use strict';

const Save = {
    key: 'cosmopolis_save',
    indexKey: 'athun_saves_index_v1',
    activeKey: 'athun_active_save_v1',
    slotPrefix: 'athun_save_v1_',
    worldKey: 'athun_shared_world_v1',

    // Una sola pestaña puede mantener abierta una sesión de juego por origen.
    // Web Locks evita que dos pestañas lean y sobrescriban simultáneamente el mismo localStorage.
    sessionLockName: 'athun-active-game-session-v1',
    sessionLockPromise: null,
    sessionLockController: null,
    sessionLockRequest: null,
    sessionLockHeld: false,

    claimSessionLock() {
        const lockManager = typeof navigator !== 'undefined' ? navigator.locks : null;
        if (!lockManager || typeof lockManager.request !== 'function' ||
            typeof AbortController !== 'function') {
            // Compatibilidad: el juego sigue funcionando, pero el navegador no garantiza
            // exclusión entre pestañas cuando Web Locks no está disponible.
            return Promise.resolve({ supported: false, acquired: true });
        }
        if (this.sessionLockPromise) return this.sessionLockPromise;

        const controller = new AbortController();
        this.sessionLockController = controller;
        this.sessionLockHeld = false;

        this.sessionLockPromise = new Promise(resolve => {
            let settled = false;
            const finish = result => {
                if (settled) return;
                settled = true;
                resolve(result);
            };

            let request;
            try {
                request = lockManager.request(
                    this.sessionLockName,
                    { mode: 'exclusive', ifAvailable: true, signal: controller.signal },
                    lock => {
                        if (!lock) {
                            finish({ supported: true, acquired: false });
                            return;
                        }

                        this.sessionLockHeld = true;
                        finish({ supported: true, acquired: true });

                        // Mantener el bloqueo mientras exista este documento.
                        // El navegador lo libera al destruir el contexto; la señal también
                        // permite liberar el bloqueo de forma determinista en las pruebas.
                        return new Promise(release => {
                            const releaseLock = () => release();
                            if (controller.signal.aborted) releaseLock();
                            else controller.signal.addEventListener('abort', releaseLock, { once: true });
                        });
                    }
                );
            } catch (error) {
                finish({ supported: true, acquired: false, error });
                return;
            }

            this.sessionLockRequest = Promise.resolve(request).catch(error => {
                if (!settled) finish({ supported: true, acquired: false, error });
                this.sessionLockHeld = false;
            });
        });

        return this.sessionLockPromise;
    },

    releaseSessionLock() {
        if (this.sessionLockController && !this.sessionLockController.signal.aborted) {
            this.sessionLockController.abort();
        }
        const request = this.sessionLockRequest || Promise.resolve();
        this.sessionLockController = null;
        this.sessionLockPromise = null;
        this.sessionLockRequest = null;
        this.sessionLockHeld = false;
        return request;
    },

    emptyWorld() {
        return { locations: [], connections: [], entities: {}, facts: [], events: [], changes: [], relationships: {} };
    },

    readJSON(key) {
        try {
            const raw = localStorage.getItem(key);
            if (!raw) return null;
            const value = JSON.parse(raw);
            return value && typeof value === 'object' && !Array.isArray(value) ? value : null;
        } catch (error) {
            console.error('No se pudo leer el registro ' + key + ':', error);
            return null;
        }
    },

    writeVerified(key, value) {
        const serialized = JSON.stringify(value);
        localStorage.setItem(key, serialized);
        return localStorage.getItem(key) === serialized;
    },

    writeGlobalWorldVerified(world) {
        try {
            const raw = localStorage.getItem(this.worldKey);
            if (raw !== null) {
                let current;
                try {
                    current = JSON.parse(raw);
                } catch (error) {
                    // Un registro global ilegible no se sustituye por un mundo vacío.
                    return false;
                }
                if (!current || typeof current !== 'object' || Array.isArray(current)) return false;

                // No normalizar y reescribir campos conocidos si el registro tiene un esquema incoherente.
                const arrayFields = ['locations', 'connections', 'facts', 'events', 'changes'];
                const objectFields = ['entities', 'relationships'];
                if (arrayFields.some(field =>
                    Object.prototype.hasOwnProperty.call(current, field) && !Array.isArray(current[field])
                )) return false;
                if (objectFields.some(field =>
                    Object.prototype.hasOwnProperty.call(current, field) &&
                    (!current[field] || typeof current[field] !== 'object' || Array.isArray(current[field]))
                )) return false;
            }
            return this.writeVerified(this.worldKey, world);
        } catch (error) {
            console.error('No se pudo guardar el mundo compartido:', error);
            return false;
        }
    },

    isAthunInventoryEntry(item) {
        const normalize = value => typeof value === 'string'
            ? value.trim().replace(/\s+/g, ' ').toLocaleLowerCase('es')
            : '';
        const isAthunLabel = value => {
            const label = normalize(value);
            return label === 'athun' ||
                /^athun(?:\s+|[-_:])/.test(label) ||
                /^(?:el\s+)?grimorio(?:\s+consciente)?\s+de\s+athun$/.test(label);
        };
        if (item && typeof item === 'object' && !Array.isArray(item)) {
            const identityFields = ['id', 'itemId', 'key', 'identifier', 'uniqueId'];
            if (identityFields.some(field => /^athun(?:$|[-_:])/.test(normalize(item[field])))) return true;
            const labelFields = ['name', 'title', 'label', 'displayName', 'kind', 'type'];
            return labelFields.some(field => isAthunLabel(item[field]));
        }
        return isAthunLabel(item);
    },

    normalizeSlot(data) {
        const slot = { ...(data || {}) };
        slot.actions = Array.isArray(slot.actions) ? slot.actions : [];
        slot.world = slot.world && typeof slot.world === 'object' ? slot.world : {};
        slot.world.events = Array.isArray(slot.world.events) ? slot.world.events : [];
        slot.world.facts = Array.isArray(slot.world.facts) ? slot.world.facts : [];
        slot.world.relationships = slot.world.relationships && typeof slot.world.relationships === 'object'
            ? slot.world.relationships : {};
        if (slot.adventure && typeof slot.adventure === 'object') {
            slot.adventure.state = slot.adventure.state && typeof slot.adventure.state === 'object'
                ? slot.adventure.state : {};
            const inventory = Array.isArray(slot.adventure.state.inventory)
                ? slot.adventure.state.inventory : [];
            // Athun tiene una única representación canónica: el narrador no puede retirarlo ni crear copias.
            const withoutAthun = inventory.filter(item => !this.isAthunInventoryEntry(item));
            slot.adventure.state.inventory = ['Athun — grimorio consciente', ...withoutAthun];

            // La migración de partidas múltiples conserva también el vínculo y los recuerdos del grimorio.
            const previousAthun = slot.adventure.state.athun && typeof slot.adventure.state.athun === 'object'
                ? slot.adventure.state.athun : {};
            slot.adventure.state.athun = {
                ...previousAthun,
                id: 'athun',
                name: 'Athun',
                kind: 'Grimorio consciente',
                bond: Number.isFinite(Number(previousAthun.bond)) ? Number(previousAthun.bond) : 0,
                memories: Array.isArray(previousAthun.memories) ? previousAthun.memories : [],
                revelations: Array.isArray(previousAthun.revelations) ? previousAthun.revelations : [],
                bondHistory: (Array.isArray(previousAthun.bondHistory) ? previousAthun.bondHistory : [])
                    .slice(-30)
                    .filter(entry => entry && Number.isInteger(entry.delta) && entry.delta >= -1 && entry.delta <= 1 && typeof entry.reason === 'string')
                    .map(entry => ({ delta: entry.delta, reason: entry.reason.trim().slice(0, 240) }))
                    .filter(entry => entry.reason),
                permanent: true
            };
        }
        return slot;
    },

    rebuildIndexFromSlots() {
        const saves = [];
        if (typeof localStorage.length !== 'number' || typeof localStorage.key !== 'function') return saves;
        for (let i = 0; i < localStorage.length; i += 1) {
            const key = localStorage.key(i);
            if (!key || !key.startsWith(this.slotPrefix)) continue;
            const id = key.slice(this.slotPrefix.length);
            const slot = this.readJSON(key);
            if (!slot) continue;
            saves.push({
                id,
                name: String(slot.character && slot.character.name || 'Partida recuperada').slice(0, 80),
                title: String(slot.adventure && slot.adventure.title || 'Ficha sin aventura').slice(0, 120),
                createdAt: slot.createdAt || slot.updatedAt || new Date().toISOString(),
                updatedAt: slot.updatedAt || slot.createdAt || new Date().toISOString()
            });
        }
        return saves;
    },

    buildLegacyWorld(slot) {
        const world = this.getGlobalWorld();
        const state = slot && slot.adventure && slot.adventure.state || {};
        const discoveredBy = String(slot && slot.character && slot.character.name || '').trim().slice(0, 80);
        let changed = false;

        const locations = [
            ...(Array.isArray(state.visitedLocations) ? state.visitedLocations : []),
            state.currentLocation || (slot.adventure && slot.adventure.location) || ''
        ];
        locations.forEach(value => {
            const name = String(value || '').trim().slice(0, 120);
            if (!name) return;
            const key = name.toLocaleLowerCase('es');
            const exists = world.locations.some(item => {
                const existingName = typeof item === 'string'
                    ? item
                    : (item && typeof item === 'object' ? item.name : '');
                return String(existingName || '').trim().toLocaleLowerCase('es') === key;
            });
            if (!exists) {
                world.locations.push({
                    name,
                    discoveredBy,
                    discoveredAt: new Date().toISOString()
                });
                changed = true;
            }
        });

        const characters = state.characters && typeof state.characters === 'object' && !Array.isArray(state.characters)
            ? state.characters
            : {};
        Object.entries(characters).forEach(([fallbackName, entity]) => {
            if (!entity || typeof entity !== 'object' || Array.isArray(entity)) return;
            const name = String(entity.name || fallbackName || '').trim().slice(0, 80);
            if (!name || name.toLocaleLowerCase('es') === 'athun') return;
            const key = name.toLocaleLowerCase('es');
            if (Object.prototype.hasOwnProperty.call(world.entities, key)) return;

            Object.defineProperty(world.entities, key, {
                configurable: true,
                enumerable: true,
                writable: true,
                value: {
                    name,
                    role: String(entity.role || 'Personaje').trim().slice(0, 100),
                    firstKnownLocation: String(entity.location || '').trim().slice(0, 120),
                    discoveredBy,
                    discoveredAt: new Date().toISOString()
                }
            });
            changed = true;
        });

        return { world, changed };
    },

    ensureReady() {
        const rawIndex = localStorage.getItem(this.indexKey);
        let index = this.readJSON(this.indexKey);
        if (index && Array.isArray(index.saves) && index.saves.length) {
            // Un índice parcialmente actualizado puede omitir registros que sí llegaron a persistirse.
            // Se exploran las claves de partidas y se añaden solo los IDs ausentes, sin borrar
            // metadatos huérfanos ni campos adicionales del índice.
            const recovered = this.rebuildIndexFromSlots();
            const indexedIds = new Set(
                index.saves
                    .map(entry => entry && entry.id)
                    .filter(id => typeof id === 'string' && id.trim())
            );
            const missing = recovered.filter(entry => !indexedIds.has(entry.id));

            if (missing.length) {
                const repaired = { ...index, saves: [...index.saves, ...missing] };
                try {
                    if (!this.writeVerified(this.indexKey, repaired)) {
                        throw new Error('No se pudo verificar el índice recuperado.');
                    }
                    index = repaired;
                } catch (error) {
                    console.error('No se pudieron incorporar todas las partidas recuperables al índice:', error);
                }
            }

            const available = this.availableEntries(index);
            // No reescribir un puntero existente aunque sea huérfano: getActiveId()
            // ya ofrece la primera partida disponible como alternativa sin alterar datos.
            if (available.length && !localStorage.getItem(this.activeKey)) {
                this.activate(available[0].id);
            }
            return index;
        }

        // Si el índice se dañó o se eliminó, reconstruirlo desde los registros existentes.
        const recovered = this.rebuildIndexFromSlots();
        if (recovered.length) {
            // Si el índice era válido pero estaba vacío, conservar sus metadatos adicionales.
            const rebuilt = index && Array.isArray(index.saves)
                ? { ...index, saves: [...index.saves, ...recovered] }
                : { version: 1, saves: recovered };
            try {
                if (!this.writeVerified(this.indexKey, rebuilt)) {
                    throw new Error('No se pudo verificar el índice reconstruido.');
                }
                if (!localStorage.getItem(this.activeKey)) {
                    this.activate(recovered[0].id);
                }
                return rebuilt;
            } catch (error) {
                console.error('No se pudo reconstruir el índice de partidas:', error);
                return rebuilt;
            }
        }

        const legacy = this.readJSON(this.key);
        if (rawIndex !== null && (!index || !Array.isArray(index.saves))) {
            // Una partida heredada válida no autoriza a borrar un índice moderno ilegible.
            // Primero debe recuperarse el índice o revisarse su contenido de forma explícita.
            console.error('La migración se detuvo porque el índice moderno existente no es recuperable.');
            return { version: 1, saves: [], recoveryFailed: true };
        }
        if (!legacy) {
            if (index && Array.isArray(index.saves)) return index;
            // No reemplazar un índice ilegible si tampoco hay registros recuperables.
            if (localStorage.getItem(this.indexKey) !== null) {
                console.error('Se conserva el índice de partidas ilegible para evitar sobrescribir datos recuperables.');
                return { version: 1, saves: [], recoveryFailed: true };
            }
            const empty = { version: 1, saves: [] };
            try {
                this.writeVerified(this.indexKey, empty);
            } catch (error) {
                console.error('No se pudo inicializar el índice de partidas:', error);
            }
            return empty;
        }

        // La clave heredada nunca se borra ni se modifica: se conserva como respaldo íntegro.
        const id = 'legacy-' + String(legacy.createdAt || legacy.updatedAt || 'original')
            .replace(/[^a-zA-Z0-9-]/g, '').slice(0, 40);
        const slot = this.normalizeSlot(legacy);
        const entry = {
            id,
            name: String(slot.character && slot.character.name || 'Partida recuperada').slice(0, 80),
            title: String(slot.adventure && slot.adventure.title || 'Ficha sin aventura').slice(0, 120),
            createdAt: slot.createdAt || legacy.updatedAt || new Date().toISOString(),
            updatedAt: slot.updatedAt || legacy.updatedAt || new Date().toISOString()
        };
        const migratedIndex = index && Array.isArray(index.saves)
            ? { ...index, saves: [entry] }
            : { version: 1, saves: [entry] };
        const slotKey = this.slotPrefix + id;
        const originalSlot = localStorage.getItem(slotKey);
        const originalIndex = localStorage.getItem(this.indexKey);
        const originalActive = localStorage.getItem(this.activeKey);
        const originalWorld = localStorage.getItem(this.worldKey);

        // Un registro huérfano con el mismo ID no se sobrescribe, aunque su contenido sea ilegible.
        if (originalSlot !== null) {
            console.error('La migración se detuvo porque ya existe un registro con el identificador heredado.');
            return { version: 1, saves: [], migrationFailed: true };
        }

        const migratedWorld = this.buildLegacyWorld(slot);
        try {
            if (!this.writeVerified(slotKey, slot)) {
                throw new Error('No se pudo verificar el registro migrado.');
            }
            if (!this.writeVerified(this.indexKey, migratedIndex)) {
                throw new Error('No se pudo verificar el índice migrado.');
            }
            if (!this.writeVerified(this.activeKey, { id })) {
                throw new Error('No se pudo verificar la selección de la partida migrada.');
            }
            if (migratedWorld.changed && !this.writeGlobalWorldVerified(migratedWorld.world)) {
                throw new Error('No se pudo publicar el mundo compartido migrado.');
            }
            return migratedIndex;
        } catch (error) {
            // La migración solo se considera completa si también queda persistido el mundo compartido.
            // Ante cualquier fallo se restauran los valores exactos previos; la clave heredada permanece intacta.
            const rollback = [
                [this.worldKey, originalWorld],
                [this.activeKey, originalActive],
                [this.indexKey, originalIndex],
                [slotKey, originalSlot]
            ];
            rollback.forEach(([key, originalValue]) => {
                try {
                    if (originalValue === null) localStorage.removeItem(key);
                    else localStorage.setItem(key, originalValue);
                } catch (rollbackError) {
                    console.error('No se pudo restaurar el registro ' + key + ' tras la migración:', rollbackError);
                }
            });
            console.error('La migración de la partida heredada no se completó:', error);
            return { version: 1, saves: [], migrationFailed: true };
        }
    },
    getIndex() {
        return this.ensureReady();
    },

    availableEntries(index) {
        if (!index || !Array.isArray(index.saves)) return [];
        const seen = new Set();
        return index.saves.filter(entry => {
            const id = entry && typeof entry.id === 'string' ? entry.id : '';
            if (!id.trim() || seen.has(id) || !this.readSlot(id)) return false;
            seen.add(id);
            return true;
        });
    },

    getActiveId() {
        const index = this.ensureReady();
        const available = this.availableEntries(index);
        const active = this.readJSON(this.activeKey);
        if (active && available.some(entry => entry.id === active.id)) return active.id;
        return available.length ? available[0].id : null;
    },

    list() {
        const index = this.ensureReady();
        const available = this.availableEntries(index);
        const active = this.readJSON(this.activeKey);
        const activeId = active && available.some(entry => entry.id === active.id)
            ? active.id
            : (available.length ? available[0].id : null);
        return available.map(entry => ({ ...entry, active: entry.id === activeId }));
    },

    readSlot(id) {
        if (!id) return null;
        const raw = this.readJSON(this.slotPrefix + id);
        return raw ? this.normalizeSlot(raw) : null;
    },

    load() {
        const id = this.getActiveId();
        if (!id) return null;
        const slot = this.readSlot(id);
        if (!slot) return null;
        return { ...slot, id };
    },

    writeSlotAndIndex(id, slot, operation = 'guardar') {
        const slotKey = this.slotPrefix + id;
        const originalSlot = localStorage.getItem(slotKey);
        const originalIndex = localStorage.getItem(this.indexKey);
        if (originalSlot === null) return false;

        try {
            if (!this.writeVerified(slotKey, slot)) {
                throw new Error('No se pudo verificar el registro de la partida.');
            }
            this.updateIndexEntry(id, slot);
            return true;
        } catch (error) {
            // El registro y su índice forman una única operación lógica.
            // Si falla cualquiera de las escrituras, se restaura el estado anterior.
            try {
                if (localStorage.getItem(slotKey) !== originalSlot) {
                    localStorage.setItem(slotKey, originalSlot);
                }
                const currentIndex = localStorage.getItem(this.indexKey);
                if (originalIndex === null && currentIndex !== null) {
                    localStorage.removeItem(this.indexKey);
                } else if (originalIndex !== null && currentIndex !== originalIndex) {
                    localStorage.setItem(this.indexKey, originalIndex);
                }
            } catch (rollbackError) {
                console.error('No se pudo restaurar completamente la partida tras el fallo:', rollbackError);
            }
            console.error('No se pudo ' + operation + ' la partida:', error);
            return false;
        }
    },

    save(data) {
        const id = this.getActiveId();
        if (!id || !data || typeof data !== 'object') return false;
        const current = this.readSlot(id) || {};
        const updated = this.normalizeSlot({
            ...current,
            ...data,
            actions: data.actions !== undefined ? data.actions : (current.actions || []),
            world: {
                ...(current.world || {}),
                ...(data.world || {}),
                events: data.world && data.world.events !== undefined
                    ? data.world.events : ((current.world || {}).events || []),
                facts: data.world && data.world.facts !== undefined
                    ? data.world.facts : ((current.world || {}).facts || []),
                relationships: {
                    ...((current.world || {}).relationships || {}),
                    ...((data.world || {}).relationships || {})
                }
            },
            updatedAt: new Date().toISOString()
        });
        return this.writeSlotAndIndex(id, updated, 'guardar');
    },

    replace(data) {
        const id = this.getActiveId();
        if (!id) return this.createSlot(data.character, data.adventure, data);
        const current = this.readSlot(id) || {};
        const updated = this.normalizeSlot({
            ...data,
            world: data.world || current.world || {},
            createdAt: current.createdAt || new Date().toISOString(),
            updatedAt: new Date().toISOString()
        });
        return this.writeSlotAndIndex(id, updated, 'sustituir');
    },

    updateIndexEntry(id, slot) {
        const index = this.readJSON(this.indexKey) || { version: 1, saves: [] };
        const entries = index.saves.filter(entry => entry.id !== id);
        entries.push({
            id,
            name: String(slot.character && slot.character.name || 'Partida sin nombre').slice(0, 80),
            title: String(slot.adventure && slot.adventure.title || 'Ficha sin aventura').slice(0, 120),
            createdAt: slot.createdAt || new Date().toISOString(),
            updatedAt: slot.updatedAt || new Date().toISOString()
        });
        const updatedIndex = { ...index, saves: entries };
        if (!this.writeVerified(this.indexKey, updatedIndex)) {
            throw new Error('No se pudo verificar el índice actualizado de partidas.');
        }
    },

    createSlot(character, adventure = null, extra = {}) {
        const readiness = this.ensureReady();
        // No crear una partida sobre un índice ilegible o una migración incompleta:
        // el fallback a un índice vacío podría destruir datos que no se han podido recuperar.
        if (!readiness || readiness.recoveryFailed || readiness.migrationFailed || !Array.isArray(readiness.saves)) {
            console.error('No se puede crear una partida hasta recuperar el índice existente.');
            return false;
        }
        const originalIndex = localStorage.getItem(this.indexKey);
        const index = this.readJSON(this.indexKey);
        if (!index || !Array.isArray(index.saves)) {
            console.error('No se puede crear una partida: el índice no es legible.');
            return false;
        }
        const now = new Date().toISOString();
        const baseId = 'save-' + Date.now().toString(36) + '-' + Math.floor(Math.random() * 1000000).toString(36);
        const indexedIds = new Set(
            (Array.isArray(index.saves) ? index.saves : [])
                .map(entry => entry && entry.id)
                .filter(value => typeof value === 'string')
        );
        let id = baseId;
        let suffix = 1;
        // Una colisión nunca debe sobrescribir una partida anterior ni reutilizar un ID indexado.
        while (indexedIds.has(id) || localStorage.getItem(this.slotPrefix + id) !== null) {
            id = baseId + '-' + suffix;
            suffix += 1;
        }
        const slot = this.normalizeSlot({
            ...extra,
            character,
            adventure,
            actions: Array.isArray(extra.actions) ? extra.actions : [],
            world: extra.world || { events: [], facts: [], relationships: {} },
            createdAt: now,
            updatedAt: now
        });
        const previousActive = localStorage.getItem(this.activeKey);
        try {
            if (!this.writeVerified(this.slotPrefix + id, slot)) {
                throw new Error('No se pudo verificar el registro de la partida.');
            }
            const next = {
                ...index,
                saves: [...index.saves, {
                    id,
                    name: String(character && character.name || 'Partida sin nombre').slice(0, 80),
                    title: String(adventure && adventure.title || 'Ficha sin aventura').slice(0, 120),
                    createdAt: now,
                    updatedAt: now
                }]
            };
            if (!this.writeVerified(this.indexKey, next)) {
                throw new Error('No se pudo verificar el índice de partidas.');
            }
            if (!this.writeVerified(this.activeKey, { id })) {
                throw new Error('No se pudo activar la nueva partida.');
            }
            return id;
        } catch (error) {
            // Una creación fallida debe revertir cualquier escritura parcial.
            try {
                // Restaurar el texto original exacto, no una serialización equivalente del objeto.
                if (originalIndex === null) localStorage.removeItem(this.indexKey);
                else localStorage.setItem(this.indexKey, originalIndex);
                if (localStorage.getItem(this.indexKey) !== originalIndex) {
                    throw new Error('No se pudo verificar la restauración exacta del índice.');
                }
            } catch (rollbackError) {
                console.error('No se pudo restaurar el índice tras el fallo:', rollbackError);
            }
            try {
                localStorage.removeItem(this.slotPrefix + id);
                if (localStorage.getItem(this.slotPrefix + id) !== null) {
                    throw new Error('No se pudo verificar la retirada de la partida incompleta.');
                }
            } catch (rollbackError) {
                console.error('No se pudo retirar la partida incompleta:', rollbackError);
            }
            try {
                if (previousActive === null) localStorage.removeItem(this.activeKey);
                else localStorage.setItem(this.activeKey, previousActive);
                if (localStorage.getItem(this.activeKey) !== previousActive) {
                    throw new Error('No se pudo verificar la restauración exacta de la partida activa.');
                }
            } catch (rollbackError) {
                console.error('No se pudo restaurar la partida activa anterior:', rollbackError);
            }
            console.error('No se pudo crear la partida:', error);
            return false;
        }
    },

    activate(id) {
        const index = this.readJSON(this.indexKey);
        if (!index || !Array.isArray(index.saves) || !index.saves.some(entry => entry.id === id)) return false;
        if (!this.readSlot(id)) return false;

        const originalActive = localStorage.getItem(this.activeKey);
        let failure = null;
        try {
            if (this.writeVerified(this.activeKey, { id })) return true;
            failure = new Error('No se pudo verificar la nueva selección de partida.');
        } catch (error) {
            failure = error;
        }

        // Una escritura puede cambiar el valor y aun así fallar al verificarlo.
        // En ese caso, la selección anterior debe quedar exactamente como estaba.
        try {
            if (originalActive === null) localStorage.removeItem(this.activeKey);
            else localStorage.setItem(this.activeKey, originalActive);
            if (localStorage.getItem(this.activeKey) !== originalActive) {
                throw new Error('No se pudo verificar la restauración de la partida activa anterior.');
            }
        } catch (rollbackError) {
            console.error('No se pudo restaurar la partida activa anterior:', rollbackError);
        }

        console.error('No se pudo activar la partida:', failure);
        return false;
    },

    deleteSlot(id) {
        const index = this.readJSON(this.indexKey);
        if (!index || !Array.isArray(index.saves)) return false;

        // El índice puede conservar metadatos huérfanos por seguridad.
        // Solo se permite borrar un registro disponible si queda otra partida utilizable.
        const available = this.availableEntries(index);
        if (available.length <= 1 || !available.some(entry => entry.id === id)) return false;

        const slotKey = this.slotPrefix + id;
        const originalIndex = localStorage.getItem(this.indexKey);
        const originalSlot = localStorage.getItem(slotKey);
        const originalActive = localStorage.getItem(this.activeKey);
        if (originalSlot === null) return false;
        const wasActive = this.getActiveId() === id;
        const next = { ...index, saves: index.saves.filter(entry => entry.id !== id) };
        const nextAvailable = this.availableEntries(next);
        if (!nextAvailable.length) return false;

        try {
            if (!this.writeVerified(this.indexKey, next)) {
                throw new Error('No se pudo verificar el nuevo índice de partidas.');
            }
            localStorage.removeItem(slotKey);
            if (localStorage.getItem(slotKey) !== null) {
                throw new Error('No se pudo verificar la eliminación de los datos de la partida.');
            }
            if (wasActive && !this.writeVerified(this.activeKey, { id: nextAvailable[0].id })) {
                throw new Error('No se pudo activar la partida que sustituye a la eliminada.');
            }
            return true;
        } catch (error) {
            // La eliminación es transaccional: si falla cualquier paso, se restaura el estado anterior.
            try {
                if (originalSlot !== null && localStorage.getItem(slotKey) !== originalSlot) {
                    localStorage.setItem(slotKey, originalSlot);
                }
                if (originalIndex !== null && localStorage.getItem(this.indexKey) !== originalIndex) {
                    localStorage.setItem(this.indexKey, originalIndex);
                }
                const currentActive = localStorage.getItem(this.activeKey);
                if (originalActive === null && currentActive !== null) {
                    localStorage.removeItem(this.activeKey);
                } else if (originalActive !== null && currentActive !== originalActive) {
                    localStorage.setItem(this.activeKey, originalActive);
                }
            } catch (rollbackError) {
                console.error('No se pudo restaurar completamente la partida tras el fallo:', rollbackError);
            }
            console.error('No se pudo eliminar la partida:', error);
            return false;
        }
    },

    updateCharacter(character) {
        const current = this.load();
        if (!current) return false;
        return this.save({ character });
    },

    getGlobalWorld() {
        const world = this.readJSON(this.worldKey) || this.emptyWorld();
        world.locations = Array.isArray(world.locations) ? world.locations : [];
        world.connections = Array.isArray(world.connections) ? world.connections : [];
        world.entities = world.entities && typeof world.entities === 'object' ? world.entities : {};
        world.facts = Array.isArray(world.facts) ? world.facts : [];
        world.events = Array.isArray(world.events) ? world.events : [];
        world.changes = Array.isArray(world.changes) ? world.changes : [];
        world.relationships = world.relationships && typeof world.relationships === 'object' ? world.relationships : {};
        return world;
    },

    addGlobalLocation(name, discoveredBy) {
        const clean = String(name || '').trim().slice(0, 120);
        if (!clean) return false;
        const world = this.getGlobalWorld();
        const exists = world.locations.some(item =>
            String(typeof item === 'string' ? item : item.name).toLocaleLowerCase('es') === clean.toLocaleLowerCase('es')
        );
        if (!exists) world.locations.push({ name: clean, discoveredBy: String(discoveredBy || '').slice(0, 80), discoveredAt: new Date().toISOString() });
        return this.writeGlobalWorldVerified(world);
    },

    addGlobalConnection(from, to, discoveredBy) {
        const start = String(from || '').trim().slice(0, 120);
        const end = String(to || '').trim().slice(0, 120);
        if (!start || !end || start.toLocaleLowerCase('es') === end.toLocaleLowerCase('es')) return false;
        const world = this.getGlobalWorld();
        const addEndpoint = name => {
            const key = name.toLocaleLowerCase('es');
            if (!world.locations.some(item =>
                String(typeof item === 'string' ? item : item.name || '').trim().toLocaleLowerCase('es') === key
            )) {
                world.locations.push({
                    name,
                    discoveredBy: String(discoveredBy || '').slice(0, 80),
                    discoveredAt: new Date().toISOString()
                });
            }
        };
        addEndpoint(start);
        addEndpoint(end);
        const exists = world.connections.some(item =>
            item && String(item.from || '').toLocaleLowerCase('es') === start.toLocaleLowerCase('es') &&
            String(item.to || '').toLocaleLowerCase('es') === end.toLocaleLowerCase('es')
        );
        if (!exists) world.connections.push({
            from: start,
            to: end,
            discoveredBy: String(discoveredBy || '').slice(0, 80),
            discoveredAt: new Date().toISOString()
        });
        return this.writeGlobalWorldVerified(world);
    },

    addGlobalEntity(entity, discoveredBy) {
        if (!entity || typeof entity !== 'object') return false;
        const name = String(entity.name || '').trim().slice(0, 80);
        if (!name) return false;
        const world = this.getGlobalWorld();
        const key = name.toLocaleLowerCase('es');
        if (world.entities[key]) return true;
        // Solo se comparte la identidad básica; recuerdos, confianza y objetivos son personales.
        world.entities[key] = {
            name,
            role: String(entity.role || 'Personaje').trim().slice(0, 100),
            firstKnownLocation: String(entity.location || '').trim().slice(0, 120),
            discoveredBy: String(discoveredBy || '').slice(0, 80),
            discoveredAt: new Date().toISOString()
        };
        return this.writeGlobalWorldVerified(world);
    },

    saveGlobalWorld(world) {
        if (!world || typeof world !== 'object' || Array.isArray(world)) return false;
        const arrayFields = ['locations', 'connections', 'facts', 'events', 'changes'];
        const objectFields = ['entities', 'relationships'];
        if (arrayFields.some(field =>
            Object.prototype.hasOwnProperty.call(world, field) && !Array.isArray(world[field])
        )) return false;
        if (objectFields.some(field =>
            Object.prototype.hasOwnProperty.call(world, field) &&
            (!world[field] || typeof world[field] !== 'object' || Array.isArray(world[field]))
        )) return false;

        const current = this.getGlobalWorld();
        const mergeEntries = (existing, incoming, keyOf) => {
            const merged = Array.isArray(existing) ? existing.slice() : [];
            const positions = new Map();
            merged.forEach((entry, index) => {
                const key = keyOf(entry);
                if (key && !positions.has(key)) positions.set(key, index);
            });
            (Array.isArray(incoming) ? incoming : []).forEach(entry => {
                const key = keyOf(entry);
                if (!key || !positions.has(key)) {
                    if (key) positions.set(key, merged.length);
                    merged.push(entry);
                    return;
                }
                const index = positions.get(key);
                const previous = merged[index];
                if (typeof previous === 'string' && entry && typeof entry === 'object' && !Array.isArray(entry)) {
                    merged[index] = entry;
                } else if (previous && typeof previous === 'object' && !Array.isArray(previous) &&
                    entry && typeof entry === 'object' && !Array.isArray(entry)) {
                    // La versión ya persistida conserva la primera atribución y los datos confirmados.
                    merged[index] = { ...entry, ...previous };
                }
            });
            return merged;
        };
        const locationKey = value => String(
            typeof value === 'string' ? value : (value && value.name) || ''
        ).trim().toLocaleLowerCase('es');
        const connectionKey = value => {
            const from = String(value && value.from || '').trim().toLocaleLowerCase('es');
            const to = String(value && value.to || '').trim().toLocaleLowerCase('es');
            return from && to ? from + '\u0000' + to : '';
        };
        const recordKey = value => {
            if (typeof value === 'string') return 'string:' + value.trim().toLocaleLowerCase('es');
            if (!value || typeof value !== 'object') return '';
            if (value.id !== undefined && value.id !== null) return 'id:' + String(value.id);
            if (value.createdAt) {
                return 'created:' + String(value.createdAt) + '|' +
                    String(value.category || '') + '|' + String(value.description || '');
            }
            return 'json:' + JSON.stringify(value);
        };
        const incoming = world;
        const currentEntities = current.entities || {};
        const incomingEntities = incoming.entities || {};
        const currentRelationships = current.relationships || {};
        const incomingRelationships = incoming.relationships || {};
        const entities = { ...incomingEntities, ...currentEntities };
        Object.keys(incomingEntities).forEach(key => {
            if (Object.prototype.hasOwnProperty.call(currentEntities, key) &&
                currentEntities[key] && incomingEntities[key] &&
                typeof currentEntities[key] === 'object' && typeof incomingEntities[key] === 'object') {
                entities[key] = { ...incomingEntities[key], ...currentEntities[key] };
            }
        });

        const updated = {
            ...incoming,
            ...current,
            locations: mergeEntries(current.locations, incoming.locations, locationKey),
            connections: mergeEntries(current.connections, incoming.connections, connectionKey),
            entities,
            facts: mergeEntries(current.facts, incoming.facts, recordKey),
            events: mergeEntries(current.events, incoming.events, recordKey),
            changes: mergeEntries(current.changes, incoming.changes, recordKey),
            relationships: { ...incomingRelationships, ...currentRelationships }
        };
        return this.writeGlobalWorldVerified(updated);
    },

    exists() {
        return Boolean(this.getActiveId());
    }
};

window.Save = Save;
