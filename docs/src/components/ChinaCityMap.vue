<template>
  <div>
    <MapComponent
      :center="[105, 35]"
      :zoom="3.5"
      width="100%"
      height="80vh"
      @map-loaded="handleMapLoaded"
    />
    <div 
      v-if="tooltip.show" 
      class="tooltip"
      :style="{ left: tooltip.x + 'px', top: tooltip.y + 'px' }"
    >
      {{ tooltip.name }}
    </div>
  </div>
</template>

<script setup>
import { ref, onUnmounted } from 'vue';
import { withBase } from 'vitepress';
import MapComponent from '@/components/map.vue';
import { useDeckOverlay } from '@/composables/useDeckOverlay.js';
import { GeoJsonLayer } from '@deck.gl/layers';
import provincesUrl from '../../map/中国_省.geojson?url';
import citiesUrl from '../../map/中国_市.geojson?url';
import cityPages from '../../map/city-pages.json';

const tooltip = ref({ show: false, x: 0, y: 0, name: '' });

let deckMap = null;

const handleMapLoaded = (map) => {
  deckMap = useDeckOverlay(map);
  deckMap.setProps({
    layers: [
      new GeoJsonLayer({
        id: 'china-provinces',
        data: provincesUrl,
        filled: true,
        stroked: true,
        getFillColor: [255, 255, 255, 255],
        getLineColor: [119, 119, 119, 255],
        lineWidthUnits: 'pixels',
        getLineWidth: 1,
        pickable: false
      }),
      new GeoJsonLayer({
        id: 'china-cities',
        data: citiesUrl,
        dataTransform: collection => collection.features.filter(city => cityPages[city.properties.gb]),
        filled: true,
        stroked: true,
        lineWidthMinPixels: 1,
        getFillColor: [0, 100, 200, 150],
        getLineColor: [255, 255, 255, 100],
        getLineWidth: 1,
        pickable: true,
        autoHighlight: true,
        highlightColor: [255, 200, 0, 200],
        
        onHover: info => {
          const city = info.object?.properties;
          if (city?.gb) {
            tooltip.value = {
              show: true,
              x: info.x,
              y: info.y,
              name: name: cityPages[city.gb]?.replace(/^[^_]+_/, '').replace(/_apos_/g, "'") || city.name
            };
            document.body.style.cursor = 'pointer';
          } else {
            tooltip.value.show = false;
            document.body.style.cursor = 'default';
          }
        },
        
        onClick: info => {
          const page = cityPages[info.object?.properties.gb];
          if (page) {
            window.open(withBase(`/map/city/${encodeURIComponent(page)}.html`), '_blank');
          }
        }
      })
    ]
  });
};

onUnmounted(() => {
  if (deckMap) {
    deckMap.finalize();
  }
});
</script>

<style scoped>
.tooltip {
  position: absolute;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 8px 12px;
  border-radius: 4px;
  font-size: 14px;
  z-index: 1000;
  pointer-events: none;
}
</style>
