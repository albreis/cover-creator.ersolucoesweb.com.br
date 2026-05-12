<template>
  <div class="generator">

    <!-- ── Canvas preview ── -->
    <div class="preview-wrap">
      <div class="preview-label">{{ canvasW }} × {{ canvasH }}</div>
      <div class="canvas-container" ref="containerRef">
        <canvas
          ref="canvasRef"
          :width="canvasW"
          :height="canvasH"
          :style="{ cursor: dragCursor }"
          @mousedown="onMouseDown"
          @mousemove="onCanvasMouseMove"
        />
      </div>
    </div>

    <!-- ── Sidebar ── -->
    <aside class="sidebar">

      <!-- Header -->
      <div class="sidebar-header">
        <span class="sidebar-title">🎬 Capas YT</span>
        <button class="btn-download" @click="download">⬇ PNG</button>
      </div>

      <!-- Tabs -->
      <div class="tabs">
        <button :class="['tab', activeTab === 'layers'  && 'active']"  @click="activeTab = 'layers'">Layers</button>
        <button :class="['tab', activeTab === 'canvas'  && 'active']"  @click="activeTab = 'canvas'">Canvas</button>
        <button :class="['tab', activeTab === 'grid'    && 'active']"  @click="activeTab = 'grid'">Grid</button>
        <button :class="['tab', activeTab === 'presets' && 'active']"  @click="activeTab = 'presets'">Presets</button>
      </div>

      <!-- ── TAB: Layers ── -->
      <div v-if="activeTab === 'layers'" class="tab-content">

        <!-- Layer list -->
        <div
          class="layers-list"
          @dragover.prevent
          @drop.prevent="onListDrop($event)"
        >
          <div
            v-for="layer in [...layers].reverse()"
            :key="layer.id"
            class="layer-row"
            :class="{ active: selectedId === layer.id, 'drag-over': dragOverId === layer.id }"
            draggable="true"
            @click="selectLayer(layer.id)"
            @dragstart="onRowDragStart($event, layer.id)"
            @dragend="onRowDragEnd"
            @dragover.prevent="dragOverId = layer.id"
            @dragleave="dragOverId = null"
            @drop.prevent.stop="onRowDrop($event, layer.id)"
          >
            <i v-if="layer.type === 'icon'" :class="['fas', layer.faClass]" class="layer-fa-icon"></i>
            <span v-else-if="layer.type === 'separator'" class="layer-icon sep-icon">▬</span>
            <span v-else class="layer-icon">{{ layer.type === 'text' ? '✦' : '🖼' }}</span>
            <span class="layer-label">{{ layerLabel(layer) }}</span>
            <div class="layer-actions">
              <button title="Subir"   @click.stop="moveLayer(layer.id, 1)">↑</button>
              <button title="Descer"  @click.stop="moveLayer(layer.id, -1)">↓</button>
              <button title="Visível"    @click.stop="toggleVisible(layer.id)">{{ layer.visible !== false ? '👁' : '🙈' }}</button>
              <button title="Duplicar"   @click.stop="duplicateLayer(layer.id)">⧉</button>
              <button class="btn-del" title="Remover" @click.stop="removeLayer(layer.id)">✕</button>
            </div>
          </div>
        </div>

        <!-- Add buttons -->
        <div class="add-bar">
          <button class="btn-add" @click="addTextLayer()">+ Texto</button>
          <button class="btn-add" @click="addSquareLayer()">+ Quadrado</button>
          <button class="btn-add" @click="addBadgeLayer()">+ Badge</button>
          <button class="btn-add" @click="fileInputRef.click()">+ Imagem</button>
          <button class="btn-add" @click="addIconLayer()">+ Ícone FA</button>
          <button class="btn-add" @click="addSeparatorLayer()">+ Separador</button>
          <input ref="fileInputRef" type="file" accept="image/*" multiple style="display:none" @change="onFilesAdded" />
        </div>

        <!-- Selected layer props -->
        <div v-if="selected" class="layer-props">

          <!-- Common transform controls (rotation / skew) -->
          <div class="prop-group">
            <label>Transformações
              <div class="row2">
                <label>Rotação (°)
                  <input type="range" min="-180" max="180" v-model.number="selected.rotation" @input="draw" />
                </label>
                <label>Skew X (°)
                  <input type="range" min="-80" max="80" v-model.number="selected.skewX" @input="draw" />
                </label>
              </div>
              <div class="row2">
                <label>Skew Y (°)
                  <input type="range" min="-80" max="80" v-model.number="selected.skewY" @input="draw" />
                </label>
                <label>Reset
                  <div style="display:flex; gap:6px;">
                    <button class="btn-add" style="flex:1" @click.prevent="(selected.rotation=0, selected.skewX=0, selected.skewY=0, draw())">Reset</button>
                  </div>
                </label>
              </div>
            </label>
          </div>

          <!-- ── TEXT layer ── -->
          <template v-if="selected.type === 'text'">
            <div class="prop-group">
              <label>Texto
                <textarea v-model="selected.text" rows="3" @input="draw" />
              </label>
            </div>
            <div class="prop-group">
              <label>Estilo
                <select v-model="selected.style" @change="draw">
                  <option value="title">Título</option>
                  <option value="subtitle">Subtítulo</option>
                  <option value="badge">Badge</option>
                  <option value="brand">Marca</option>
                  <option value="body">Corpo</option>
                </select>
              </label>
            </div>
            <div class="row2">
              <label>Cor texto
                <input type="color" v-model="selected.color" @input="draw" />
              </label>
              <label v-if="selected.style === 'badge'">Fundo
                <input type="color" v-model="selected.bgColor" @input="draw" />
              </label>
            </div>
            <div v-if="selected.style === 'badge'" class="row2">
              <label>Padding H
                <input type="number" v-model.number="selected.paddingX" min="0" max="120" @input="draw" />
              </label>
              <label>Padding V
                <input type="number" v-model.number="selected.paddingY" min="0" max="120" @input="draw" />
              </label>
            </div>
            <div v-if="selected.style === 'badge'" class="prop-group">
              <label>Alinhamento
                <div class="align-btns">
                  <button :class="['align-btn', (selected.textAlign ?? 'left') === 'left'   && 'align-active']" @click="selected.textAlign = 'left';   draw()">&#9664; Esq</button>
                  <button :class="['align-btn', (selected.textAlign ?? 'left') === 'center' && 'align-active']" @click="selected.textAlign = 'center'; draw()">&#9650; Centro</button>
                  <button :class="['align-btn', (selected.textAlign ?? 'left') === 'right'  && 'align-active']" @click="selected.textAlign = 'right';  draw()">Dir &#9654;</button>
                </div>
              </label>
            </div>
            <div class="row2">
              <label>Fonte
                <select v-model="selected.font" @change="onFontChange">
                  <option v-for="f in FONTS" :key="f" :value="f">{{ f }}</option>
                </select>
              </label>
              <label>Tamanho
                <input type="number" v-model.number="selected.size" min="8" max="200" @input="draw" />
              </label>
            </div>
            <div class="row2">
              <label>Altura da linha
                <input type="number" step="0.01" min="0.5" max="3" v-model.number="selected.lineHeight" placeholder="Auto" @input="draw" />
              </label>
              <label></label>
            </div>
            <div class="row2">
              <label>Outra fonte Google
                <div style="display:flex; gap:6px;">
                  <input type="text" v-model="customFontName" placeholder="ex: Roboto+Slab ou Roboto Slab" />
                  <button class="btn-add" @click.prevent="addCustomFont(customFontName)">Adicionar</button>
                </div>
              </label>
              <label></label>
            </div>
            <div class="row2">
              <label>Peso
                <input type="text" v-model="selected.weight" placeholder="400 | 700 | bold" @input="draw" />
              </label>
              <label>Opacidade (%)
                <input type="number" v-model.number="selected.opacity" min="0" max="100" @input="draw" />
              </label>
            </div>
            <div class="hint">🖱 Arraste no canvas · <kbd>Shift</kbd> trava eixo</div>
          </template>

          <!-- ── IMAGE layer ── -->
          <template v-else-if="selected.type === 'image'">
            <label>Escala (%)
              <div class="range-row">
                <input type="range" min="5" max="300" v-model.number="selected.scale" @input="draw" />
                <span class="val">{{ selected.scale }}%</span>
              </div>
            </label>
            <label>Opacidade (%)
              <div class="range-row">
                <input type="range" min="5" max="100" v-model.number="selected.opacity" @input="draw" />
                <span class="val">{{ selected.opacity }}%</span>
              </div>
            </label>
            <div class="hint">🖱 Arraste no canvas · <kbd>Shift</kbd> trava eixo</div>
          </template>

          <!-- ── ICON layer ── -->
          <template v-else-if="selected.type === 'icon'">
            <div class="prop-group">
              <label>Buscar ícone
                <input type="text" v-model="faSearch" placeholder="ex: star, fire, bolt..." />
              </label>
            </div>
            <div class="icon-grid">
              <button
                v-for="ic in filteredIcons"
                :key="ic.cls"
                :title="ic.name"
                :class="['icon-btn', selected.faClass === ic.cls && 'icon-btn-active']"
                @click="selected.faClass = ic.cls; selected.unicode = ic.unicode; selected.name = ic.name; draw()"
              ><i :class="['fas', ic.cls]"></i></button>
            </div>
            <div class="row2">
              <label>Cor
                <input type="color" v-model="selected.color" @input="draw" />
              </label>
              <label>Tamanho
                <input type="number" v-model.number="selected.size" min="16" max="600" @input="draw" />
              </label>
            </div>
            <label>Opacidade (%)
              <div class="range-row">
                <input type="range" min="5" max="100" v-model.number="selected.opacity" @input="draw" />
                <span class="val">{{ selected.opacity }}%</span>
              </div>
            </label>
            <div class="hint">🖱 Arraste no canvas · <kbd>Shift</kbd> trava eixo</div>
          </template>

          <!-- ── SEPARATOR layer ── -->
          <template v-else-if="selected.type === 'separator'">
            <div class="prop-group">
              <label>Estilo
                <div class="sep-style-grid">
                  <button
                    v-for="s in SEP_STYLES"
                    :key="s.id"
                    :title="s.name"
                    :class="['sep-style-btn', selected.sepStyle === s.id && 'sep-style-active']"
                    @click="selected.sepStyle = s.id; draw()"
                  >
                    <svg :viewBox="s.preview" xmlns="http://www.w3.org/2000/svg"><path :d="s.path" stroke="currentColor" stroke-width="2" fill="none" stroke-linecap="round"/></svg>
                    <span>{{ s.name }}</span>
                  </button>
                </div>
              </label>
            </div>
            <div class="row2">
              <label>Cor
                <input type="color" v-model="selected.color" @input="draw" />
              </label>
              <label>Espessura
                <input type="number" v-model.number="selected.thickness" min="1" max="30" @input="draw" />
              </label>
            </div>
            <label>Largura (%)
              <div class="range-row">
                <input type="range" min="5" max="100" v-model.number="selected.widthPct" @input="draw" />
                <span class="val">{{ selected.widthPct }}%</span>
              </div>
            </label>
            <label>Opacidade (%)
              <div class="range-row">
                <input type="range" min="5" max="100" v-model.number="selected.opacity" @input="draw" />
                <span class="val">{{ selected.opacity }}%</span>
              </div>
            </label>
            <label v-if="selected.sepStyle === 'gradient'">
              Cor 2 (gradiente)
              <input type="color" v-model="selected.color2" @input="draw" />
            </label>
            <div class="hint">🖱 Arraste no canvas · <kbd>Shift</kbd> trava eixo</div>
          </template>

          <!-- ── SQUARE layer ── -->
          <template v-else-if="selected.type === 'square'">
            <div class="prop-group">
              <label>Cor
                <input type="color" v-model="selected.color" @input="draw" />
              </label>
            </div>
            <div class="row2">
              <label>Largura (px)
                <input type="number" v-model.number="selected.w" min="1" max="4000" @input="(selected.lock?selected.h=selected.w:null, draw())" />
              </label>
              <label>Altura (px)
                <input type="number" v-model.number="selected.h" min="1" max="4000" @input="(selected.lock?selected.w=selected.h:null, draw())" />
              </label>
            </div>
            <div class="row2">
              <label>Lock proporção
                <div style="display:flex; align-items:center; gap:6px;">
                  <input type="checkbox" v-model="selected.lock" @change="draw" />
                  <span style="color:#94a3b8; font-size:12px">Manter proporção</span>
                </div>
              </label>
              <label>Border radius (px)
                <input type="range" min="0" max="500" v-model.number="selected.borderRadius" @input="draw" />
              </label>
            </div>
            <div class="prop-group">
              <label>Ângulo (°)
                <div class="range-row">
                  <input type="range" min="-180" max="180" v-model.number="selected.rotation" @input="draw" />
                  <span class="val">{{ selected.rotation }}°</span>
                </div>
              </label>
            </div>
            <label>Opacidade (%)
              <div class="range-row">
                <input type="range" min="0" max="100" v-model.number="selected.opacity" @input="draw" />
                <span class="val">{{ selected.opacity }}%</span>
              </div>
            </label>
            <div class="hint">🖱 Arraste no canvas · <kbd>Shift</kbd> trava eixo</div>
          </template>

        </div>
        <div v-else class="empty-hint">Selecione um layer para editar</div>
      </div>

      <!-- ── TAB: Canvas ── -->
      <div v-if="activeTab === 'canvas'" class="tab-content">
        <div class="prop-group">
          <label>Formato do canvas
            <div class="format-grid">
              <button
                v-for="fmt in CANVAS_FORMATS"
                :key="fmt.id"
                :class="['fmt-btn', canvasFormat === fmt.id && 'fmt-btn-active']"
                @click="canvasFormat = fmt.id"
              >{{ fmt.id }}</button>
            </div>
            <div class="fmt-desc">{{ CANVAS_FORMATS.find(f => f.id === canvasFormat)?.label }}</div>
          </label>
        </div>
        <label>Divisão painel esq. (%)
          <div class="range-row">
            <input type="range" min="20" max="90" v-model.number="split" @input="draw" />
            <span class="val">{{ split }}%</span>
          </div>
        </label>
        <div class="row2">
          <label>Cor esquerda <input type="color" v-model="leftBg"  @input="draw" /></label>
          <label>Cor direita  <input type="color" v-model="rightBg" @input="draw" /></label>
        </div>
        <label class="checkbox-label">
          <input type="checkbox" v-model="showGlow" @change="draw" /> Glow decorativo
        </label>
      </div>

      <!-- ── TAB: Grid ── -->
      <div v-if="activeTab === 'grid'" class="tab-content">
        <label class="checkbox-label">
          <input type="checkbox" v-model="gridEnabled" @change="draw" /> Mostrar grid
        </label>
        <label class="checkbox-label">
          <input type="checkbox" v-model="snapEnabled" /> Snap to grid
        </label>
        <label>Tamanho da célula (px)
          <div class="range-row">
            <input type="range" min="10" max="160" step="2" v-model.number="gridSize" @input="draw" />
            <span class="val">{{ gridSize }}px</span>
          </div>
        </label>
        <label>Cor da linha
          <input type="color" v-model="gridColor" @input="draw" />
        </label>
        <label>Opacidade (%)
          <div class="range-row">
            <input type="range" min="5" max="80" v-model.number="gridOpacity" @input="draw" />
            <span class="val">{{ gridOpacity }}%</span>
          </div>
        </label>
      </div>

      <!-- ── TAB: Presets ── -->
      <div v-if="activeTab === 'presets'" class="tab-content">

        <div class="prop-group">
          <label>Salvar configuração atual
            <div class="preset-save-row">
              <input
                type="text"
                v-model="presetName"
                placeholder="Nome do preset"
                @keydown.enter.prevent="savePreset"
              />
              <button class="btn-add" @click="savePreset">💾 Salvar</button>
            </div>
          </label>
        </div>

        <div class="prop-group">
          <label>Importar / Exportar
            <div class="preset-save-row">
              <button class="btn-add" @click="downloadCurrentAsPreset">⬇ Baixar atual</button>
              <button class="btn-add" @click="presetFileInput.click()">⬆ Importar JSON</button>
              <input
                ref="presetFileInput"
                type="file"
                accept="application/json,.json"
                style="display:none"
                @change="onPresetFileSelected"
              />
            </div>
          </label>
        </div>

        <div class="prop-group">
          <label>Presets salvos</label>
          <div v-if="!presets.length" class="preset-empty">
            Nenhum preset salvo ainda.
          </div>
          <div v-else class="preset-list">
            <div v-for="p in presets" :key="p.id" class="preset-row">
              <span class="preset-name" :title="p.name">{{ p.name }}</span>
              <span class="preset-date">{{ formatPresetDate(p.savedAt) }}</span>
              <div class="preset-actions">
                <button title="Carregar"      @click="loadPreset(p.id)">⤓</button>
                <button title="Baixar JSON"   @click="downloadPreset(p.id)">⬇</button>
                <button title="Sobrescrever"  @click="overwritePreset(p.id)">↻</button>
                <button class="btn-del" title="Remover" @click="deletePreset(p.id)">✕</button>
              </div>
            </div>
          </div>
        </div>

        <div class="prop-group preset-help">
          Os presets ficam guardados no <code>localStorage</code> deste navegador.
          Imagens grandes podem ser omitidas se o limite de armazenamento for atingido.
        </div>
      </div>

    </aside>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import logoUrl from '../logo.png'

let W = 1280
let H = 720

const CANVAS_FORMATS = [
  { id: '16:9', label: '16:9 — YouTube (1280×720)',          w: 1280, h:  720 },
  { id: '4:5',  label: '4:5 — Post Instagram (1080×1350)',   w: 1080, h: 1350 },
  { id: '1:1',  label: '1:1 — Quadrado (1080×1080)',         w: 1080, h: 1080 },
  { id: '9:16', label: '9:16 — Stories / Reels (1080×1920)', w: 1080, h: 1920 },
]
const canvasFormat = ref('16:9')
const canvasW = computed(() => CANVAS_FORMATS.find(f => f.id === canvasFormat.value)?.w ?? 1280)
const canvasH = computed(() => CANVAS_FORMATS.find(f => f.id === canvasFormat.value)?.h ?? 720)

const canvasRef    = ref(null)
const containerRef = ref(null)
const fileInputRef = ref(null)
const activeTab    = ref('layers')

// ── Google Fonts ───────────────────────────────────────────────────
const FONTS = [
  'Anton','Bangers','Bebas Neue','Caveat','Inter','Roboto Condensed',
  'Lato','Montserrat','Nunito','Oswald','Pacifico',
  'Poppins','Raleway','Roboto','Ubuntu',
]
const _loadedFonts = new Set(['Inter','Caveat','Roboto Condensed'])

const customFontName = ref('')

async function addCustomFont(name) {
  const n = (name || '').trim()
  if (!n) return
  await ensureFont(n)
  if (!FONTS.includes(n)) FONTS.push(n)
  if (selected.value) {
    selected.value.font = n
    try {
      const w = selected.value.weight || 400
      const s = selected.value.size || 16
      await Promise.race([
        document.fonts.load(`${w} ${s}px "${n}"`),
        document.fonts.load(`1em "${n}"`),
        new Promise((res) => setTimeout(res, 800))
      ])
    } catch(_) {}
  }
  customFontName.value = ''
  draw()
  setTimeout(draw, 120)
}

// ── Font Awesome ───────────────────────────────────────────────────
const FA_ICONS = [
  { name:'user',          cls:'fa-user',             unicode:'\uf007' },
  { name:'star',          cls:'fa-star',             unicode:'\uf005' },
  { name:'heart',         cls:'fa-heart',            unicode:'\uf004' },
  { name:'check',         cls:'fa-check',            unicode:'\uf00c' },
  { name:'xmark',         cls:'fa-xmark',            unicode:'\uf00d' },
  { name:'play',          cls:'fa-play',             unicode:'\uf04b' },
  { name:'pause',         cls:'fa-pause',            unicode:'\uf04c' },
  { name:'stop',          cls:'fa-stop',             unicode:'\uf04d' },
  { name:'music',         cls:'fa-music',            unicode:'\uf001' },
  { name:'video',         cls:'fa-video',            unicode:'\uf03d' },
  { name:'camera',        cls:'fa-camera',           unicode:'\uf030' },
  { name:'fire',          cls:'fa-fire',             unicode:'\uf06d' },
  { name:'bolt',          cls:'fa-bolt',             unicode:'\uf0e7' },
  { name:'crown',         cls:'fa-crown',            unicode:'\uf521' },
  { name:'trophy',        cls:'fa-trophy',           unicode:'\uf091' },
  { name:'flag',          cls:'fa-flag',             unicode:'\uf024' },
  { name:'location',      cls:'fa-location-dot',     unicode:'\uf3c5' },
  { name:'home',          cls:'fa-house',            unicode:'\uf015' },
  { name:'code',          cls:'fa-code',             unicode:'\uf121' },
  { name:'gamepad',       cls:'fa-gamepad',          unicode:'\uf11b' },
  { name:'rocket',        cls:'fa-rocket',           unicode:'\uf135' },
  { name:'dollar',        cls:'fa-dollar-sign',      unicode:'\uf155' },
  { name:'chart-bar',     cls:'fa-chart-bar',        unicode:'\uf080' },
  { name:'lightbulb',     cls:'fa-lightbulb',        unicode:'\uf0eb' },
  { name:'brain',         cls:'fa-brain',            unicode:'\uf5dc' },
  { name:'thumbs-up',     cls:'fa-thumbs-up',        unicode:'\uf164' },
  { name:'thumbs-down',   cls:'fa-thumbs-down',      unicode:'\uf165' },
  { name:'comment',       cls:'fa-comment',          unicode:'\uf075' },
  { name:'share',         cls:'fa-share',            unicode:'\uf064' },
  { name:'bell',          cls:'fa-bell',             unicode:'\uf0f3' },
  { name:'lock',          cls:'fa-lock',             unicode:'\uf023' },
  { name:'shield',        cls:'fa-shield-halved',    unicode:'\uf3ed' },
  { name:'circle-info',   cls:'fa-circle-info',      unicode:'\uf05a' },
  { name:'eye',           cls:'fa-eye',              unicode:'\uf06e' },
  { name:'magnifier',     cls:'fa-magnifying-glass', unicode:'\uf002' },
  { name:'gear',          cls:'fa-gear',             unicode:'\uf013' },
  { name:'wifi',          cls:'fa-wifi',             unicode:'\uf1eb' },
  { name:'mobile',        cls:'fa-mobile-screen',    unicode:'\uf3cd' },
  { name:'laptop',        cls:'fa-laptop',           unicode:'\uf109' },
  { name:'globe',         cls:'fa-globe',            unicode:'\uf0ac' },
  { name:'download',      cls:'fa-download',         unicode:'\uf019' },
  { name:'upload',        cls:'fa-upload',           unicode:'\uf093' },
  { name:'link',          cls:'fa-link',             unicode:'\uf0c1' },
  { name:'pen',           cls:'fa-pen',              unicode:'\uf304' },
  { name:'trash',         cls:'fa-trash',            unicode:'\uf1f8' },
  { name:'plus',          cls:'fa-plus',             unicode:'\uf067' },
  { name:'minus',         cls:'fa-minus',            unicode:'\uf068' },
  { name:'arrow-right',   cls:'fa-arrow-right',      unicode:'\uf061' },
  { name:'arrow-left',    cls:'fa-arrow-left',       unicode:'\uf060' },
  { name:'arrow-up',      cls:'fa-arrow-up',         unicode:'\uf062' },
  { name:'arrow-down',    cls:'fa-arrow-down',       unicode:'\uf063' },
  { name:'bars',          cls:'fa-bars',             unicode:'\uf0c9' },
  { name:'circle-check',  cls:'fa-circle-check',     unicode:'\uf058' },
  { name:'circle-x',      cls:'fa-circle-xmark',     unicode:'\uf057' },
  { name:'circle-plus',   cls:'fa-circle-plus',      unicode:'\uf055' },
  { name:'angles-right',  cls:'fa-angles-right',     unicode:'\uf101' },
  { name:'quote-left',    cls:'fa-quote-left',       unicode:'\uf10d' },
  { name:'hashtag',       cls:'fa-hashtag',          unicode:'\uf292' },
  { name:'at',            cls:'fa-at',               unicode:'\uf1fa' },
  { name:'envelope',      cls:'fa-envelope',         unicode:'\uf0e0' },
  { name:'phone',         cls:'fa-phone',            unicode:'\uf095' },
  { name:'youtube',       cls:'fa-youtube',          unicode:'\uf167' },
  { name:'instagram',     cls:'fa-instagram',        unicode:'\uf16d' },
  { name:'twitter',       cls:'fa-twitter',          unicode:'\uf099' },
  { name:'twitch',        cls:'fa-twitch',           unicode:'\uf1e8' },
  { name:'discord',       cls:'fa-discord',          unicode:'\uf392' },
]
const faSearch = ref('')
const filteredIcons = computed(() => {
  const q = faSearch.value.trim().toLowerCase()
  if (!q) return FA_ICONS
  return FA_ICONS.filter(ic => ic.name.includes(q))
})

let _faReady = false
async function ensureFA() {
  if (_faReady) return
  if (!document.querySelector('link[data-fa]')) {
    await new Promise(resolve => {
      const link = document.createElement('link')
      link.rel = 'stylesheet'; link.dataset.fa = '1'
      link.href = 'https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css'
      link.onload = resolve; link.onerror = resolve
      document.head.appendChild(link)
    })
  }
  try {
    // Wait for the specific font face to load (with a short timeout fallback).
    await Promise.race([
      document.fonts.load(`1em "${name}"`),
      new Promise((res) => setTimeout(res, 1500))
    ])
    await document.fonts.ready
  } catch(_) {}
  _faReady = true
}

async function ensureFont(name) {
  if (_loadedFonts.has(name)) return
  await new Promise((resolve) => {
    if (document.querySelector(`link[data-font="${name}"]`)) { resolve(); return }
    const link = document.createElement('link')
    link.rel = 'stylesheet'
    link.dataset.font = name
    // Request all standard weights so users can choose any weight freely
    link.href = `https://fonts.googleapis.com/css2?family=${name.replace(/ /g,'+')}:wght@100;200;300;400;500;600;700;800;900&display=swap`
    link.onload = resolve; link.onerror = resolve
    document.head.appendChild(link)
  })
  try { await document.fonts.ready } catch(_) {}
  _loadedFonts.add(name)
}

async function onFontChange() {
  if (!selected.value) return
  const name = selected.value.font
  await ensureFont(name)
  try {
    const w = selected.value.weight || 400
    const s = selected.value.size || 16
    // try to load specific weight+size face, fallback to generic load
    await Promise.race([
      document.fonts.load(`${w} ${s}px "${name}"`),
      document.fonts.load(`1em "${name}"`),
      new Promise((res) => setTimeout(res, 800))
    ])
  } catch(_) {}
  draw()
  // extra redraws to cover delayed font application in some browsers
  setTimeout(draw, 80)
  setTimeout(draw, 250)
}

// ── Canvas settings ────────────────────────────────────────────────
const split    = ref(63)
const leftBg   = ref('#E8E4D9')
const rightBg  = ref('#1E90FF')
const showGlow = ref(true)

// ── Grid settings ──────────────────────────────────────────────────
const gridEnabled = ref(false)
const snapEnabled = ref(true)
const gridSize    = ref(10)
const gridColor   = ref('#ffffff')
const gridOpacity = ref(20)

function snapV(v) {
  if (!snapEnabled.value) return v
  return Math.round(v / gridSize.value) * gridSize.value
}

// ── Layers ─────────────────────────────────────────────────────────
let _idSeq   = 0
const layers     = ref([])
const selectedId = ref(null)
const selected   = computed(() => layers.value.find(l => l.id === selectedId.value) ?? null)

function selectLayer(id) { selectedId.value = id; draw() }

function layerLabel(layer) {
  if (layer.type === 'text')      return layer.text?.split('\n')[0]?.slice(0,24) || '(sem texto)'
  if (layer.type === 'image')     return layer.name || 'imagem'
  if (layer.type === 'icon')      return layer.name || 'ícone'
  if (layer.type === 'separator') return `Separador · ${SEP_STYLES.find(s=>s.id===layer.sepStyle)?.name ?? layer.sepStyle}`
  if (layer.type === 'square')    return `Quadrado · ${((layer.w ?? layer.size) || 0)}×${((layer.h ?? layer.size) || 0)}px`
  return '?'
}

const SEP_STYLES = [
  { id:'solid',     name:'Sólida',    preview:'0 0 60 10', path:'M0 5 L60 5' },
  { id:'dashed',    name:'Tracejada', preview:'0 0 60 10', path:'M0 5 L10 5 M16 5 L26 5 M32 5 L42 5 M48 5 L58 5' },
  { id:'dotted',    name:'Pontilhada',preview:'0 0 60 10', path:'M2 5 L2 5 M10 5 L10 5 M18 5 L18 5 M26 5 L26 5 M34 5 L34 5 M42 5 L42 5 M50 5 L50 5 M58 5 L58 5' },
  { id:'double',    name:'Dupla',     preview:'0 0 60 14', path:'M0 3 L60 3 M0 11 L60 11' },
  { id:'wave',      name:'Onda',      preview:'0 0 60 14', path:'M0 7 C7 1,13 13,20 7 S33 1,40 7 S53 13,60 7' },
  { id:'zigzag',    name:'Zigue-zague',preview:'0 0 60 14',path:'M0 7 L8 2 L16 12 L24 2 L32 12 L40 2 L48 12 L56 2 L60 5' },
  { id:'diamonds',  name:'Losangos',  preview:'0 0 60 14', path:'M6 7 L12 2 L18 7 L12 12 Z M30 7 L36 2 L42 7 L36 12 Z' },
  { id:'gradient',  name:'Degradê',   preview:'0 0 60 10', path:'M0 5 L60 5' },
]

function addSeparatorLayer() {
  const id = ++_idSeq
  layers.value.push({
    id, type:'separator', visible:true,
    x: 76, y: H * 0.5,
    sepStyle:  'solid',
    color:     '#ffffff',
    color2:    '#00000000',
    thickness: 3,
    widthPct:  40,
    opacity:   100,
    rotation:  0,
    skewX:     0,
    skewY:     0,
  })
  selectedId.value = id
  draw()
  return id
}

function addSquareLayer() {
  const id = ++_idSeq
  layers.value.push({
    id, type: 'square', visible: true,
    x: 120, y: 120,
    w: 160, h: 160, lock: true,
    color: '#ffffff',
    borderRadius: 20,
    rotation: 0, // degrees
    skewX: 0, skewY: 0,
    opacity: 100,
  })
  selectedId.value = id
  draw()
  return id
}

function addTextLayer(overrides = {}) {
  const id = ++_idSeq
  layers.value.push({
    id, type:'text', visible:true,
    x:80, y:80,
    text:'Novo texto', style:'title',
    color:'#ffffff', bgColor:'#2563eb',
    font:'Inter', size:80, weight:'800', opacity:100,
    rotation:0, skewX:0, skewY:0,
    lineHeight: undefined,
    ...overrides,
  })
  selectedId.value = id
  draw()
  return id
}

function addImageLayer(el, url, name, extra = {}) {
  const id = ++_idSeq
  layers.value.push({
    id, type:'image', visible:true,
    el, url, name,
    x: W * 0.5, y: H * 0.05,
    scale:55, opacity:100,
    rotation:0, skewX:0, skewY:0,
    ...extra,
  })
  selectedId.value = id
  draw()
  return id
}

function addBadgeLayer() {
  addTextLayer({ text:'BADGE', style:'badge', color:'#ffffff', bgColor:'#2563eb', font:'Inter', size:28, weight:'700', x:80, y:80, paddingX:22, paddingY:12 })
}

function addIconLayer(icon = FA_ICONS[0]) {
  const id = ++_idSeq
  layers.value.push({
    id, type:'icon', visible:true,
    x: W*0.5, y: H*0.4,
    unicode: icon.unicode,
    faClass: icon.cls,
    name: icon.name,
    color: '#ffffff',
    size: 120,
    opacity: 100,
    rotation: 0, skewX:0, skewY:0,
  })
  selectedId.value = id
  draw()
  return id
}

function removeLayer(id) {
  layers.value = layers.value.filter(l => l.id !== id)
  if (selectedId.value === id) selectedId.value = layers.value[layers.value.length - 1]?.id ?? null
  draw()
}

function duplicateLayer(id) {
  const src = layers.value.find(l => l.id === id)
  if (!src) return
  const newId = ++_idSeq
  const clone = { ...src, id: newId, x: src.x + 20, y: src.y + 20 }
  const idx = layers.value.findIndex(l => l.id === id)
  layers.value.splice(idx + 1, 0, clone)
  selectedId.value = newId
  draw()
}

function moveLayer(id, dir) {
  const arr = layers.value
  const idx = arr.findIndex(l => l.id === id)
  const next = idx + dir
  if (next < 0 || next >= arr.length) return
  ;[arr[idx], arr[next]] = [arr[next], arr[idx]]
  draw()
}

// ── Layer list drag-and-drop reorder ──────────────────────────────
const dragOverId = ref(null)
let _dragSrcId = null

function onRowDragStart(e, id) {
  _dragSrcId = id
  e.dataTransfer.effectAllowed = 'move'
  e.dataTransfer.setData('text/plain', String(id))
}

function onRowDragEnd() {
  _dragSrcId  = null
  dragOverId.value = null
}

function onRowDrop(e, targetId) {
  dragOverId.value = null
  if (_dragSrcId === null || _dragSrcId === targetId) return
  reorderLayer(_dragSrcId, targetId)
}

function onListDrop() {
  dragOverId.value = null
}

// The list renders layers in REVERSE order (top layer first).
// When the user drops srcId onto targetId, move srcId so it sits
// just above targetId in the render order (i.e. higher z-index).
function reorderLayer(srcId, targetId) {
  const arr = layers.value
  const srcIdx    = arr.findIndex(l => l.id === srcId)
  const targetIdx = arr.findIndex(l => l.id === targetId)
  if (srcIdx === -1 || targetIdx === -1) return
  const [item] = arr.splice(srcIdx, 1)
  const insertAt = srcIdx < targetIdx ? targetIdx : targetIdx
  arr.splice(insertAt, 0, item)
  draw()
}

function toggleVisible(id) {
  const l = layers.value.find(l => l.id === id)
  if (l) { l.visible = l.visible === false ? true : false; draw() }
}

function onFilesAdded(e) {
  Array.from(e.target.files).forEach(file => {
    const url = URL.createObjectURL(file)
    const el  = new Image()
    el.onload = () => { addImageLayer(el, url, file.name.replace(/\.[^.]+$/, '')); draw() }
    el.src = url
  })
  e.target.value = ''
}

function createDefaultLayers() {
  return new Promise(resolve => {
    const logoEl = new Image()
    logoEl.onload = () => {
      addImageLayer(logoEl, logoUrl, 'logo', { x: W*0.69, y: H*0.04, scale:70, isDefault:true })
      addTextLayer({ text:'NOVO', style:'badge', color:'#ffffff', bgColor:'#2563eb', font:'Inter', size:24, weight:'700', x:76, y:200 })
      addTextLayer({ text:'Título do\nSeu Vídeo', style:'title', color:'#1a1a1a', font:'Inter', size:88, weight:'800', x:76, y:260 })
      addTextLayer({ text:'Uma descrição curta aqui', style:'subtitle', color:'#444444', font:'Inter', size:36, weight:'400', x:76, y:520 })
      addTextLayer({ text:'umatag', style:'brand', color:'#ffffff', font:'Caveat', size:52, weight:'700', x:W*0.82, y:H*0.88 })
      selectedId.value = null
      resolve()
    }
    logoEl.onerror = resolve
    logoEl.src = logoUrl
  })
}

// ── Bounds cache ───────────────────────────────────────────────────
let _bounds = {}

function imgRect(layer) {
  const maxH = H * 0.92
  const h    = maxH * (layer.scale / 100)
  const w    = h * (layer.el.naturalWidth / layer.el.naturalHeight)
  return { x: layer.x, y: layer.y, w, h }
}

function inRect(pt, r) {
  return pt.x >= r.x && pt.x <= r.x + r.w && pt.y >= r.y && pt.y <= r.y + r.h
}

function hitTest(pt) {
  for (let i = layers.value.length - 1; i >= 0; i--) {
    const l = layers.value[i]
    if (l.visible === false) continue
    const b = _bounds[l.id]
    if (b && inRect(pt, b)) return l
  }
  return null
}

// ── Drag ──────────────────────────────────────────────────────────
const dragCursor = ref('default')
let _drag = null

function canvasPt(e) {
  const rect = canvasRef.value.getBoundingClientRect()
  return { x:(e.clientX-rect.left)*(W/rect.width), y:(e.clientY-rect.top)*(H/rect.height) }
}

// Window-level handlers registered only while dragging,
// so moving the mouse outside the canvas doesn't break the drag.
function _onWindowMouseMove(e) {
  if (!_drag) return
  const pt = canvasPt(e)
  let dx = pt.x - _drag.startPt.x
  let dy = pt.y - _drag.startPt.y
  if (e.shiftKey) { if (Math.abs(dx) >= Math.abs(dy)) dy=0; else dx=0 }
  _drag.layer.x = snapV(_drag.origX + dx)
  _drag.layer.y = snapV(_drag.origY + dy)
  draw()
}

function _onWindowMouseUp() {
  if (_drag) {
    _drag = null
    dragCursor.value = 'default'
    window.removeEventListener('mousemove', _onWindowMouseMove)
    window.removeEventListener('mouseup',   _onWindowMouseUp)
  }
}

function onMouseDown(e) {
  e.preventDefault()
  const pt  = canvasPt(e)
  const hit = hitTest(pt)
  if (!hit) { selectedId.value = null; draw(); return }
  selectLayer(hit.id)
  _drag = { layer:hit, startPt:{...pt}, origX:hit.x, origY:hit.y }
  dragCursor.value = 'grabbing'
  window.addEventListener('mousemove', _onWindowMouseMove)
  window.addEventListener('mouseup',   _onWindowMouseUp)
}

// Hover cursor update when not dragging
function onCanvasMouseMove(e) {
  if (_drag) return
  dragCursor.value = hitTest(canvasPt(e)) ? 'grab' : 'default'
}

// ── Draw helpers ──────────────────────────────────────────────────
function wrapText(ctx, text, x, y, maxW, lh) {
  const words = text.split(' ')
  let line = '', cy = y
  for (let i = 0; i < words.length; i++) {
    const test = line + words[i] + ' '
    if (ctx.measureText(test).width > maxW && i > 0) {
      ctx.fillText(line.trim(), x, cy); line = words[i]+' '; cy += lh
    } else { line = test }
  }
  ctx.fillText(line.trim(), x, cy)
}

function roundRect(ctx, x, y, w, h, r) {
  ctx.beginPath()
  ctx.moveTo(x+r,y); ctx.lineTo(x+w-r,y); ctx.arcTo(x+w,y,x+w,y+r,r)
  ctx.lineTo(x+w,y+h-r); ctx.arcTo(x+w,y+h,x+w-r,y+h,r)
  ctx.lineTo(x+r,y+h); ctx.arcTo(x,y+h,x,y+h-r,r)
  ctx.lineTo(x,y+r); ctx.arcTo(x,y,x+r,y,r)
  ctx.closePath()
}

function _degToRad(d) { return (d || 0) * Math.PI / 180 }

function _computeTransformedAABB(rect, cx, cy, rotationDeg, skewXDeg, skewYDeg) {
  const rot = _degToRad(rotationDeg || 0)
  const sx = Math.tan(_degToRad(skewXDeg || 0))
  const sy = Math.tan(_degToRad(skewYDeg || 0))
  const cos = Math.cos(rot), sin = Math.sin(rot)
  const corners = [
    { x: rect.x,       y: rect.y },
    { x: rect.x + rect.w, y: rect.y },
    { x: rect.x,       y: rect.y + rect.h },
    { x: rect.x + rect.w, y: rect.y + rect.h },
  ]
  let xs = [], ys = []
  for (const p of corners) {
    let rx = p.x - cx, ry = p.y - cy
    // rotate
    const rrx = cos * rx - sin * ry
    const rry = sin * rx + cos * ry
    // skew (apply after rotate)
    const fx = rrx + sx * rry
    const fy = sy * rrx + rry
    const ax = fx + cx, ay = fy + cy
    xs.push(ax); ys.push(ay)
  }
  const minX = Math.min(...xs), maxX = Math.max(...xs)
  const minY = Math.min(...ys), maxY = Math.max(...ys)
  return { x: minX, y: minY, w: maxX - minX, h: maxY - minY }
}

function _applyLayerTransform(ctx, layer, rect) {
  const rotation = layer.rotation || 0
  const skewX = layer.skewX || 0
  const skewY = layer.skewY || 0
  const cx = rect.x + rect.w / 2
  const cy = rect.y + rect.h / 2
  ctx.translate(cx, cy)
  ctx.rotate(_degToRad(rotation))
  ctx.transform(1, Math.tan(_degToRad(skewY)), Math.tan(_degToRad(skewX)), 1, 0, 0)
  ctx.translate(-cx, -cy)
}

function drawSelection(ctx, b) {
  if (!b) return
  ctx.save()
  ctx.strokeStyle='#3b82f6'; ctx.lineWidth=2; ctx.setLineDash([8,5])
  ctx.strokeRect(b.x-5,b.y-5,b.w+10,b.h+10)
  const hs=8; ctx.fillStyle='#3b82f6'; ctx.setLineDash([])
  ctx.fillRect(b.x-5,          b.y-5,          hs, hs)
  ctx.fillRect(b.x+b.w+5-hs,  b.y-5,          hs, hs)
  ctx.fillRect(b.x-5,          b.y+b.h+5-hs,  hs, hs)
  ctx.fillRect(b.x+b.w+5-hs,  b.y+b.h+5-hs,  hs, hs)
  ctx.restore()
}

function drawGrid(ctx) {
  const hex = gridColor.value.replace('#','')
  const r=parseInt(hex.slice(0,2),16), g=parseInt(hex.slice(2,4),16), b=parseInt(hex.slice(4,6),16)
  ctx.save()
  ctx.strokeStyle=`rgba(${r},${g},${b},${gridOpacity.value/100})`
  ctx.lineWidth=1
  for (let x=0; x<=W; x+=gridSize.value) { ctx.beginPath(); ctx.moveTo(x,0); ctx.lineTo(x,H); ctx.stroke() }
  for (let y=0; y<=H; y+=gridSize.value) { ctx.beginPath(); ctx.moveTo(0,y); ctx.lineTo(W,y); ctx.stroke() }
  ctx.restore()
}

function drawTextLayer(ctx, layer, forExport) {
  const { x, y, style, color, bgColor, font, size, weight, opacity } = layer
  const text = layer.text ?? ''
  ctx.save()
  ctx.globalAlpha = opacity / 100

  let b = null

  if (style === 'badge') {
    const pad = { x: layer.paddingX ?? 22, y: layer.paddingY ?? 12 }
    const align = layer.textAlign ?? 'left'
    ctx.font = `${weight} ${size}px '${font}', sans-serif`
    const lines = text.split('\n')
    const lh = size * (layer.lineHeight ?? 1.2)
    const maxLineW = Math.max(...lines.map(l => ctx.measureText(l.toUpperCase()).width), 1)
    const tw = maxLineW + pad.x * 2
    const th = lines.length * lh + pad.y * 2
    b = { x, y, w: tw, h: th }
    _bounds[layer.id] = b
    // apply transforms (rotation/skew) before drawing
    _applyLayerTransform(ctx, layer, b)
    ctx.fillStyle = bgColor || '#2563eb'
    roundRect(ctx, x, y, tw, th, 6); ctx.fill()
    ctx.fillStyle = color; ctx.textBaseline = 'middle'
    lines.forEach((line, i) => {
      const txt = line.toUpperCase()
      const lineW = ctx.measureText(txt).width
      let tx
      if (align === 'center')     tx = x + tw / 2 - lineW / 2
      else if (align === 'right') tx = x + tw - pad.x - lineW
      else                        tx = x + pad.x
      ctx.fillText(txt, tx, y + pad.y + lh * i + lh / 2)
    })

  } else if (style === 'title') {
    ctx.font=`${weight} ${size}px '${font}', sans-serif`; ctx.textBaseline='top'
    const lines=text.split('\n'), lh=size*(layer.lineHeight ?? 1.15)
    const maxW=Math.max(...lines.map(l=>ctx.measureText(l).width), 1)
    b = { x, y, w:maxW, h:lines.length*lh }
    _bounds[layer.id] = b
    _applyLayerTransform(ctx, layer, b)
    ctx.fillStyle=color
    lines.forEach((line,i)=>ctx.fillText(line,x,y+i*lh))

  } else if (style === 'brand') {
    ctx.font=`${weight} ${size}px '${font}', cursive`; ctx.textBaseline='alphabetic'; ctx.textAlign='center'
    const tw=ctx.measureText(text).width
    b = { x:x-tw/2, y:y-size, w:tw, h:size*1.2 }
    _bounds[layer.id] = b
    _applyLayerTransform(ctx, layer, b)
    ctx.fillStyle=color; ctx.fillText(text,x,y); ctx.textAlign='left'

  } else {
    ctx.font=`${weight} ${size}px '${font}', sans-serif`; ctx.textBaseline='top'
    const maxW=W-x-20, lh=size*(layer.lineHeight ?? 1.4)
    b = { x, y, w:Math.min(ctx.measureText(text).width, maxW), h:lh*3 }
    _bounds[layer.id] = b
    _applyLayerTransform(ctx, layer, b)
    ctx.fillStyle=color; wrapText(ctx,text,x,y,maxW,lh)
  }

  ctx.restore()
  // compute transformed bounds (account rotation/skew)
  const tb = _computeTransformedAABB(b, b.x + b.w/2, b.y + b.h/2, layer.rotation||0, layer.skewX||0, layer.skewY||0)
  _bounds[layer.id] = tb
  if (!forExport && selectedId.value === layer.id && tb) drawSelection(ctx, tb)
}

function drawSeparatorLayer(ctx, layer, forExport) {
  const { x, y, sepStyle, color, color2, thickness, widthPct, opacity } = layer
  const len = (widthPct / 100) * W
  const hit = Math.max(thickness + 10, 20)
  const b = { x, y: y - hit/2, w: len, h: hit }
  _bounds[layer.id] = b

  ctx.save()
  ctx.globalAlpha = opacity / 100
  ctx.lineWidth   = thickness
  ctx.lineCap     = 'round'
  // apply transforms (rotation/skew) so separator follows layer transform
  _applyLayerTransform(ctx, layer, b)

  if (sepStyle === 'gradient') {
    const g = ctx.createLinearGradient(x, y, x + len, y)
    g.addColorStop(0, color)
    g.addColorStop(1, color2 || 'transparent')
    ctx.strokeStyle = g
  } else {
    ctx.strokeStyle = color
  }

  ctx.beginPath()
  if (sepStyle === 'solid' || sepStyle === 'gradient') {
    ctx.moveTo(x, y); ctx.lineTo(x + len, y)
    ctx.stroke()

  } else if (sepStyle === 'dashed') {
    ctx.setLineDash([thickness * 6, thickness * 3])
    ctx.moveTo(x, y); ctx.lineTo(x + len, y)
    ctx.stroke()
    ctx.setLineDash([])

  } else if (sepStyle === 'dotted') {
    ctx.setLineDash([1, thickness * 3.5])
    ctx.moveTo(x, y); ctx.lineTo(x + len, y)
    ctx.stroke()
    ctx.setLineDash([])

  } else if (sepStyle === 'double') {
    const gap = Math.max(thickness * 2, 6)
    ctx.moveTo(x, y - gap/2); ctx.lineTo(x + len, y - gap/2)
    ctx.moveTo(x, y + gap/2); ctx.lineTo(x + len, y + gap/2)
    ctx.stroke()

  } else if (sepStyle === 'wave') {
    const amp = thickness * 3
    const period = amp * 6
    ctx.moveTo(x, y)
    for (let px = x; px < x + len; px += period) {
      ctx.bezierCurveTo(px + period*0.25, y - amp, px + period*0.25, y - amp, px + period*0.5, y)
      ctx.bezierCurveTo(px + period*0.75, y + amp, px + period*0.75, y + amp, px + period, y)
    }
    ctx.stroke()

  } else if (sepStyle === 'zigzag') {
    const step = Math.max(thickness * 5, 20)
    const amp  = step * 0.7
    ctx.moveTo(x, y)
    let px = x, up = true
    while (px < x + len) {
      px = Math.min(px + step, x + len)
      ctx.lineTo(px, y + (up ? -amp : amp))
      up = !up
    }
    ctx.stroke()

  } else if (sepStyle === 'diamonds') {
    const s = Math.max(thickness * 4, 14)
    ctx.lineWidth = Math.max(thickness * 0.7, 1)
    for (let px = x + s; px < x + len - s; px += s * 3) {
      ctx.beginPath()
      ctx.moveTo(px, y - s/2)
      ctx.lineTo(px + s/2, y)
      ctx.lineTo(px, y + s/2)
      ctx.lineTo(px - s/2, y)
      ctx.closePath()
      ctx.stroke()
    }
  }

  ctx.restore()
  const tb = _computeTransformedAABB(b, b.x + b.w/2, b.y + b.h/2, layer.rotation||0, layer.skewX||0, layer.skewY||0)
  _bounds[layer.id] = tb
  if (!forExport && selectedId.value === layer.id) drawSelection(ctx, tb)
}

function drawSquareLayer(ctx, layer, forExport) {
  const { x, y, color, borderRadius, rotation, opacity, skewX, skewY } = layer
  const w = layer.w ?? layer.size ?? 100
  const h = layer.h ?? layer.size ?? 100
  // if layer previously used 'size', ensure w/h are set for persistence
  if (layer.w === undefined && layer.size !== undefined) { layer.w = layer.size }
  if (layer.h === undefined && layer.size !== undefined) { layer.h = layer.size }
  const b0 = { x, y, w, h }
  const tb = _computeTransformedAABB(b0, x + w/2, y + h/2, rotation||0, skewX||0, skewY||0)
  _bounds[layer.id] = tb

  ctx.save()
  ctx.globalAlpha = (opacity ?? 100) / 100
  _applyLayerTransform(ctx, layer, b0)
  ctx.fillStyle = color || '#ffffff'
  roundRect(ctx, x, y, w, h, borderRadius || 0)
  ctx.fill()
  ctx.restore()

  if (!forExport && selectedId.value === layer.id) drawSelection(ctx, tb)
}

function drawIconLayer(ctx, layer, forExport) {
  const { x, y, size, color, opacity } = layer
  const unicode = layer.unicode ?? '\uf128'  // fallback: fa-question
  ctx.save()
  ctx.globalAlpha = opacity / 100
  ctx.font = `900 ${size}px 'Font Awesome 6 Free'`
  ctx.textBaseline = 'top'
  ctx.fillStyle = color
  const w = Math.max(ctx.measureText(unicode).width, size * 0.8)
  const b = { x, y, w, h: size * 1.2 }
  const tb = _computeTransformedAABB(b, b.x + b.w/2, b.y + b.h/2, layer.rotation||0, layer.skewX||0, layer.skewY||0)
  _bounds[layer.id] = tb
  _applyLayerTransform(ctx, layer, b)
  ctx.fillText(unicode, x, y)
  ctx.restore()
  if (!forExport && selectedId.value === layer.id) drawSelection(ctx, tb)
}

function draw(forExport = false) {
  const canvas = canvasRef.value; if (!canvas) return
  const ctx = canvas.getContext('2d')
  _bounds = {}
  ctx.clearRect(0,0,W,H)

  const leftW = Math.round((split.value/100)*W)
  ctx.fillStyle=leftBg.value;  ctx.fillRect(0,0,leftW,H)
  ctx.fillStyle=rightBg.value; ctx.fillRect(leftW,0,W-leftW,H)

  if (showGlow.value) {
    const gx=leftW+(W-leftW)*0.55, gy=H*0.45
    const gr=ctx.createRadialGradient(gx,gy,10,gx,gy,(W-leftW)*0.9)
    gr.addColorStop(0,'rgba(255,255,255,0.18)'); gr.addColorStop(1,'rgba(0,0,0,0)')
    ctx.fillStyle=gr; ctx.fillRect(leftW,0,W-leftW,H)
  }

  if (gridEnabled.value && !forExport) drawGrid(ctx)

  for (const layer of layers.value) {
    if (layer.visible === false) continue
    if (layer.type === 'image') {
      if (!layer.el?.naturalWidth || !layer.el?.naturalHeight) continue
      const { x,y,w,h } = imgRect(layer)
      const ib0 = { x,y,w,h }
      const ib = _computeTransformedAABB(ib0, x + w/2, y + h/2, layer.rotation||0, layer.skewX||0, layer.skewY||0)
      _bounds[layer.id] = ib
      ctx.save()
      ctx.globalAlpha = (layer.opacity ?? 100) / 100
      _applyLayerTransform(ctx, layer, ib0)
      try { ctx.drawImage(layer.el, x, y, w, h) } catch(_) {}
      ctx.restore()
      if (!forExport && selectedId.value===layer.id) drawSelection(ctx, ib)
    } else if (layer.type === 'separator') {
      drawSeparatorLayer(ctx, layer, forExport)
    } else if (layer.type === 'square') {
      drawSquareLayer(ctx, layer, forExport)
    } else if (layer.type === 'icon') {
      drawIconLayer(ctx, layer, forExport)
    } else {
      drawTextLayer(ctx, layer, forExport)
    }
  }

  // decorative diamond
  const dX=leftW+(W-leftW)*0.88, dY=H*0.8, dS=10
  ctx.fillStyle='rgba(255,255,255,0.6)'; ctx.beginPath()
  ctx.moveTo(dX,dY-dS); ctx.lineTo(dX+dS,dY); ctx.lineTo(dX,dY+dS); ctx.lineTo(dX-dS,dY)
  ctx.closePath(); ctx.fill()
}

function download() {
  draw(true)
  const a=document.createElement('a'); a.download='capa-youtube.png'
  a.href=canvasRef.value.toDataURL('image/png'); a.click()
  draw()
}

// ── Persistence ────────────────────────────────────────────────────
const STORAGE_KEY = 'yt-cover-layers-v1'
let _isRestoring = false

async function imgToDataUrl(el) {
  const c=document.createElement('canvas'); c.width=el.naturalWidth; c.height=el.naturalHeight
  c.getContext('2d').drawImage(el,0,0); return c.toDataURL('image/png')
}

async function serializeState({ slim = false } = {}) {
  const layersData = await Promise.all(layers.value.map(async (l) => {
    if (l.type === 'image') {
      return {
        ...l,
        el: undefined,
        dataUrl: (slim || l.isDefault) ? null : await imgToDataUrl(l.el),
      }
    }
    return { ...l }
  }))
  return {
    split:split.value, leftBg:leftBg.value, rightBg:rightBg.value, showGlow:showGlow.value,
    gridEnabled:gridEnabled.value, snapEnabled:snapEnabled.value,
    gridSize:gridSize.value, gridColor:gridColor.value, gridOpacity:gridOpacity.value,
    layers:layersData, idSeq:_idSeq,
  }
}

async function applyState(state) {
  _isRestoring = true
  split.value=state.split??63; leftBg.value=state.leftBg??'#E8E4D9'; rightBg.value=state.rightBg??'#1E90FF'
  showGlow.value=state.showGlow??true
  gridEnabled.value=state.gridEnabled??false; snapEnabled.value=state.snapEnabled??true
  gridSize.value=state.gridSize??10; gridColor.value=state.gridColor??'#ffffff'; gridOpacity.value=state.gridOpacity??20
  _idSeq=state.idSeq??0
  const restored=await Promise.all((state.layers||[]).map(l=>l.type==='image'?loadImgLayer(l):Promise.resolve(l)))
  layers.value=restored.filter(Boolean)
  // Ensure any fonts referenced by restored text layers are loaded before drawing
  try {
    const fontsToLoad = Array.from(new Set(layers.value.filter(l => l.type === 'text' && l.font).map(l => l.font)))
    if (fontsToLoad.length) {
      await Promise.all(fontsToLoad.map(f => ensureFont(f).catch(() => {})))
      // give browsers a short moment to apply the loaded fonts
      await new Promise(r => setTimeout(r, 120))
    }
  } catch (_) {}
  selectedId.value = null
  _isRestoring=false
  draw()
}

async function saveToStorage() {
  if (_isRestoring) return
  const payload = await serializeState()
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(payload)) }
  catch(_) {
    const slim = await serializeState({ slim:true })
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(slim)) } catch(__) {}
  }
}

function loadImgLayer(data) {
  const src = data.isDefault ? logoUrl : data.dataUrl
  if (!src) return Promise.resolve(null)
  return new Promise(resolve => {
    const el=new Image()
    el.onload=()=>resolve({...data, el, url:src})
    el.onerror=()=>resolve(null)
    el.src=src
  })
}

async function restoreFromStorage() {
  const raw=localStorage.getItem(STORAGE_KEY); if (!raw) return false
  let state; try { state=JSON.parse(raw) } catch(_) { return false }
  await applyState(state)
  return true
}

// ── Presets ───────────────────────────────────────────────────────
const PRESETS_KEY = 'yt-cover-presets-v1'
const presets    = ref([])
const presetName = ref('')

function loadPresetsIndex() {
  try {
    const raw = localStorage.getItem(PRESETS_KEY)
    presets.value = raw ? JSON.parse(raw) : []
  } catch(_) { presets.value = [] }
}

function persistPresetsIndex() {
  // Index stores only metadata; full state lives under per-preset keys.
  const meta = presets.value.map(({ id, name, savedAt }) => ({ id, name, savedAt }))
  try { localStorage.setItem(PRESETS_KEY, JSON.stringify(meta)) } catch(_) {}
}

function presetStorageKey(id) { return `yt-cover-preset-${id}` }

async function writePresetState(id) {
  const payload = await serializeState()
  const key = presetStorageKey(id)
  try { localStorage.setItem(key, JSON.stringify(payload)) }
  catch(_) {
    const slim = await serializeState({ slim:true })
    try { localStorage.setItem(key, JSON.stringify(slim)) }
    catch(__) {
      alert('Não foi possível salvar o preset: armazenamento cheio.')
      return false
    }
  }
  return true
}

async function savePreset() {
  const name = (presetName.value || '').trim()
  if (!name) { alert('Dê um nome ao preset.'); return }
  const existing = presets.value.find(p => p.name.toLowerCase() === name.toLowerCase())
  if (existing) {
    if (!confirm(`Já existe um preset chamado "${name}". Sobrescrever?`)) return
    if (await writePresetState(existing.id)) {
      existing.savedAt = Date.now()
      persistPresetsIndex()
    }
    return
  }
  const id = `${Date.now()}-${Math.random().toString(36).slice(2,7)}`
  if (!(await writePresetState(id))) return
  presets.value.unshift({ id, name, savedAt: Date.now() })
  persistPresetsIndex()
  presetName.value = ''
}

async function overwritePreset(id) {
  const p = presets.value.find(x => x.id === id); if (!p) return
  if (!confirm(`Sobrescrever "${p.name}" com a configuração atual?`)) return
  if (await writePresetState(id)) {
    p.savedAt = Date.now()
    persistPresetsIndex()
  }
}

async function loadPreset(id) {
  const raw = localStorage.getItem(presetStorageKey(id))
  if (!raw) { alert('Preset não encontrado.'); return }
  let state; try { state = JSON.parse(raw) } catch(_) { alert('Preset corrompido.'); return }
  await applyState(state)
}

function deletePreset(id) {
  const p = presets.value.find(x => x.id === id); if (!p) return
  if (!confirm(`Remover o preset "${p.name}"?`)) return
  presets.value = presets.value.filter(x => x.id !== id)
  try { localStorage.removeItem(presetStorageKey(id)) } catch(_) {}
  persistPresetsIndex()
}

function formatPresetDate(ts) {
  if (!ts) return ''
  const d = new Date(ts)
  const pad = n => String(n).padStart(2,'0')
  return `${pad(d.getDate())}/${pad(d.getMonth()+1)} ${pad(d.getHours())}:${pad(d.getMinutes())}`
}

// ── Preset import / export ───────────────────────────────────────────
const presetFileInput = ref(null)

function _slugify(s) {
  return (s || 'preset')
    .toString()
    .normalize('NFKD').replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-zA-Z0-9-_]+/g, '-')
    .replace(/^-+|-+$/g, '')
    .toLowerCase() || 'preset'
}

function _downloadJSON(filename, obj) {
  const blob = new Blob([JSON.stringify(obj, null, 2)], { type: 'application/json' })
  const url  = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url; a.download = filename; a.click()
  setTimeout(() => URL.revokeObjectURL(url), 1000)
}

function downloadPreset(id) {
  const meta = presets.value.find(p => p.id === id); if (!meta) return
  const raw  = localStorage.getItem(presetStorageKey(id))
  if (!raw) { alert('Preset não encontrado.'); return }
  let state; try { state = JSON.parse(raw) } catch(_) { alert('Preset corrompido.'); return }
  _downloadJSON(`${_slugify(meta.name)}.preset.json`, {
    __type:    'yt-cover-preset',
    version:   1,
    name:      meta.name,
    savedAt:   meta.savedAt,
    exportedAt: Date.now(),
    state,
  })
}

async function downloadCurrentAsPreset() {
  const name = (presetName.value || '').trim() || 'capa-atual'
  const state = await serializeState()
  _downloadJSON(`${_slugify(name)}.preset.json`, {
    __type:     'yt-cover-preset',
    version:    1,
    name,
    savedAt:    Date.now(),
    exportedAt: Date.now(),
    state,
  })
}

async function onPresetFileSelected(e) {
  const file = e.target.files?.[0]
  e.target.value = ''  // allow re-selecting same file
  if (!file) return
  let parsed
  try { parsed = JSON.parse(await file.text()) }
  catch(_) { alert('Arquivo inválido (não é JSON).'); return }

  // Accept either { __type, state } envelope or a raw state
  const state = parsed?.state ?? parsed
  if (!state || !Array.isArray(state.layers)) {
    alert('Arquivo não parece um preset válido.')
    return
  }

  const baseName = (parsed?.name || file.name.replace(/\.preset\.json$|\.json$/i, '')).trim()
  let name = baseName || 'preset-importado'
  // Ensure unique name
  const existingNames = new Set(presets.value.map(p => p.name.toLowerCase()))
  if (existingNames.has(name.toLowerCase())) {
    let i = 2
    while (existingNames.has(`${name} (${i})`.toLowerCase())) i++
    name = `${name} (${i})`
  }

  const id = `${Date.now()}-${Math.random().toString(36).slice(2,7)}`
  try {
    localStorage.setItem(presetStorageKey(id), JSON.stringify(state))
  } catch(_) {
    alert('Não foi possível salvar o preset importado: armazenamento cheio.')
    return
  }
  presets.value.unshift({ id, name, savedAt: Date.now() })
  persistPresetsIndex()

  if (confirm(`Preset "${name}" importado. Carregar agora?`)) {
    await applyState(state)
  }
}

watch(canvasFormat, () => {
  const fmt = CANVAS_FORMATS.find(f => f.id === canvasFormat.value)
  if (fmt) { W = fmt.w; H = fmt.h }
  draw()
})
watch([split,leftBg,rightBg,showGlow,gridEnabled,snapEnabled,gridSize,gridColor,gridOpacity],()=>saveToStorage())
watch(layers,()=>saveToStorage(),{deep:true})

onMounted(async () => {
  await ensureFont('Inter'); await ensureFont('Caveat'); await ensureFont('Roboto Condensed')
  await ensureFA()
  loadPresetsIndex()
  const restored = await restoreFromStorage()
  if (!restored) await createDefaultLayers()
  draw()
})

onUnmounted(() => {
  window.removeEventListener('mousemove', _onWindowMouseMove)
  window.removeEventListener('mouseup',   _onWindowMouseUp)
})
</script>

<style scoped>
* { box-sizing: border-box; }

.generator {
  display: grid;
  grid-template-columns: 1fr 360px;
  height: 100vh;
  overflow: hidden;
  background: #0a0f1a;
}

.preview-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 20px;
  overflow: hidden;
}
.preview-label { font-size:12px; color:#475569; letter-spacing:0.06em; }

.canvas-container { width:100%; display:flex; align-items:center; justify-content:center; }
.canvas-container canvas {
  max-width:100%; max-height:calc(100vh - 90px);
  object-fit:contain; border-radius:8px;
  box-shadow:0 8px 48px rgba(0,0,0,0.7);
}

/* ── Sidebar ── */
.sidebar {
  background:#0f172a;
  border-left:1px solid #1e293b;
  display:flex;
  flex-direction:column;
  overflow:hidden;
}

.sidebar-header {
  display:flex; align-items:center; justify-content:space-between;
  padding:14px 16px 10px; border-bottom:1px solid #1e293b; flex-shrink:0;
}
.sidebar-title { font-size:15px; font-weight:700; color:#f1f5f9; }

.btn-download {
  background:#2563eb; border:none; border-radius:6px;
  color:#fff; font-family:inherit; font-size:12px; font-weight:600;
  padding:6px 12px; cursor:pointer; transition:background 0.15s;
}
.btn-download:hover { background:#1d4ed8; }

/* Tabs */
.tabs { display:flex; border-bottom:1px solid #1e293b; flex-shrink:0; }
.tab {
  flex:1; background:none; border:none; border-bottom:2px solid transparent;
  color:#64748b; font-family:inherit; font-size:12px; font-weight:600;
  padding:8px 0; cursor:pointer; transition:color 0.15s,border-color 0.15s;
}
.tab:hover { color:#94a3b8; }
.tab.active { color:#3b82f6; border-bottom-color:#3b82f6; }

/* Tab content */
.tab-content {
  flex:1; overflow-y:auto; padding:12px;
  display:flex; flex-direction:column; gap:10px;
}

/* Layer list */
.layers-list { display:flex; flex-direction:column; gap:2px; max-height:220px; overflow-y:auto; }

.layer-row {
  display:flex; align-items:center; gap:6px;
  padding:6px 8px; border-radius:6px; cursor:grab;
  border:1px solid transparent; transition:background 0.1s,border-color 0.1s;
  user-select: none;
}
.layer-row:active  { cursor: grabbing; }
.layer-row:hover   { background:#1e293b; }
.layer-row.active  { background:#172554; border-color:#3b82f6; }
.layer-row.drag-over { border-color:#f59e0b; background:#1c1a0f; }

.layer-icon  { font-size:12px; flex-shrink:0; }
.layer-label { flex:1; font-size:12px; color:#cbd5e1; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }

.layer-actions { display:flex; gap:2px; flex-shrink:0; }
.layer-actions button {
  background:#1e293b; border:1px solid #334155; border-radius:3px;
  color:#94a3b8; font-size:11px; padding:1px 5px; cursor:pointer; line-height:1.5;
}
.layer-actions button:hover { color:#f1f5f9; border-color:#64748b; }
.layer-actions .btn-del { color:#f87171; }
.layer-actions .btn-del:hover { background:#7f1d1d; border-color:#ef4444; }

/* Add bar */
.add-bar { display:grid; grid-template-columns:1fr 1fr; gap:6px; flex-shrink:0; }
.btn-add {
  background:#0f172a; border:1px dashed #334155; border-radius:6px;
  color:#93c5fd; font-family:inherit; font-size:12px; font-weight:600;
  padding:7px 0; cursor:pointer; text-align:center; transition:background 0.15s;
}
.btn-add:hover { background:#1e3a5f; border-color:#3b82f6; }

/* Format selector */
.format-grid { display:flex; gap:6px; flex-wrap:wrap; margin-top:6px; }
.fmt-btn {
  background:#0f172a; border:1px solid #334155; border-radius:6px;
  color:#94a3b8; font-family:inherit; font-size:12px; font-weight:700;
  padding:6px 10px; cursor:pointer; transition:background 0.15s,border-color 0.15s,color 0.15s;
}
.fmt-btn:hover { border-color:#64748b; color:#f1f5f9; }
.fmt-btn-active { background:#1e3a5f; border-color:#3b82f6; color:#93c5fd; }
.fmt-desc { font-size:11px; color:#475569; margin-top:4px; }

/* Align buttons */
.align-btns { display:flex; gap:4px; margin-top:6px; }
.align-btn {
  flex:1; background:#0f172a; border:1px solid #334155; border-radius:6px;
  color:#94a3b8; font-family:inherit; font-size:11px; font-weight:600;
  padding:5px 0; cursor:pointer; transition:background 0.15s,border-color 0.15s,color 0.15s;
}
.align-btn:hover { border-color:#64748b; color:#f1f5f9; }
.align-active { background:#1e3a5f; border-color:#3b82f6; color:#93c5fd; }

/* Icon picker */
.icon-grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 3px;
  max-height: 150px;
  overflow-y: auto;
  background: #0a0f1a;
  border: 1px solid #1e293b;
  border-radius: 6px;
  padding: 5px;
}
.icon-btn {
  background: none;
  border: 1px solid transparent;
  border-radius: 4px;
  color: #64748b;
  cursor: pointer;
  font-size: 13px;
  padding: 5px 0;
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.1s, color 0.1s;
}
.icon-btn:hover      { background: #1e293b; color: #f1f5f9; }
.icon-btn-active     { background: #172554; border-color: #3b82f6; color: #93c5fd; }
.layer-fa-icon       { font-size: 11px; color: #94a3b8; flex-shrink: 0; width: 16px; text-align: center; }
.sep-icon            { color: #64748b; }

/* Separator style picker */
.sep-style-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 4px;
  margin-top: 4px;
}
.sep-style-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  background: #0a0f1a;
  border: 1px solid #1e293b;
  border-radius: 6px;
  color: #64748b;
  cursor: pointer;
  padding: 6px 4px 4px;
  font-size: 9px;
  transition: background 0.1s, color 0.1s, border-color 0.1s;
}
.sep-style-btn svg { width: 100%; height: 14px; }
.sep-style-btn:hover    { background: #1e293b; color: #94a3b8; }
.sep-style-active       { background: #172554 !important; border-color: #3b82f6 !important; color: #93c5fd !important; }

/* Layer props */
.layer-props {
  background:#0a1628; border:1px solid #1e293b; border-radius:8px;
  padding:10px 10px 12px; display:flex; flex-direction:column; gap:8px;
}

.prop-group { display:flex; flex-direction:column; gap:4px; }

.empty-hint { font-size:11px; color:#334155; text-align:center; padding:16px 0; }

.hint { font-size:11px; color:#334155; text-align:center; padding:2px 0; }
.hint kbd {
  background:#0f172a; border:1px solid #1e293b; border-radius:3px;
  padding:1px 5px; font-size:10px; color:#475569; font-family:inherit;
}

/* Form */
label {
  display:flex; flex-direction:column; gap:4px;
  font-size:11px; color:#94a3b8;
}

.checkbox-label {
  flex-direction:row !important; align-items:center; gap:8px;
  font-size:12px; color:#cbd5e1; cursor:pointer;
}

.row2 { display:grid; grid-template-columns:1fr 1fr; gap:8px; align-items:end; }

.range-row { display:flex; align-items:center; gap:6px; }
.range-row input[type='range'] { flex:1; }

.val { font-size:11px; color:#475569; white-space:nowrap; }

input[type='text'],
input[type='number'],
textarea,
select {
  background:#0f172a; border:1px solid #1e293b; border-radius:5px;
  color:#f1f5f9; font-family:inherit; font-size:12px;
  padding:5px 8px; outline:none; transition:border-color 0.15s;
  resize:vertical; width:100%;
}
input[type='text']:focus,
input[type='number']:focus,
textarea:focus,
select:focus { border-color:#3b82f6; }

input[type='range']    { accent-color:#3b82f6; width:100%; }
input[type='color']    { width:36px; height:28px; border:none; border-radius:4px; cursor:pointer; padding:0; background:none; }
input[type='checkbox'] { accent-color:#3b82f6; width:14px; height:14px; cursor:pointer; }

@media (max-width:900px) {
  .generator { grid-template-columns:1fr; grid-template-rows:50vh 1fr; }
}

/* ── Presets ── */
.preset-save-row {
  display:flex; gap:6px; margin-top:4px;
}
.preset-save-row input { flex:1; }
.preset-save-row .btn-add { flex:0 0 auto; padding:6px 10px; }

.preset-empty {
  font-size:11px; color:#64748b; padding:8px; text-align:center;
  background:#0f172a; border:1px dashed #1e293b; border-radius:6px;
}

.preset-list { display:flex; flex-direction:column; gap:4px; }

.preset-row {
  display:flex; align-items:center; gap:6px;
  padding:6px 8px; border-radius:6px;
  background:#0f172a; border:1px solid #1e293b;
}
.preset-row:hover { border-color:#334155; }

.preset-name {
  flex:1; font-size:12px; color:#e2e8f0;
  overflow:hidden; text-overflow:ellipsis; white-space:nowrap;
}
.preset-date { font-size:10px; color:#64748b; flex-shrink:0; }

.preset-actions { display:flex; gap:2px; flex-shrink:0; }
.preset-actions button {
  background:#1e293b; border:1px solid #334155; border-radius:3px;
  color:#94a3b8; font-size:11px; padding:2px 6px; cursor:pointer; line-height:1.4;
}
.preset-actions button:hover { color:#f1f5f9; border-color:#64748b; }
.preset-actions .btn-del { color:#f87171; }
.preset-actions .btn-del:hover { background:#7f1d1d; border-color:#ef4444; }

.preset-help {
  font-size:11px; color:#64748b; line-height:1.5;
}
.preset-help code {
  background:#0f172a; padding:1px 4px; border-radius:3px; color:#94a3b8;
}
</style>
