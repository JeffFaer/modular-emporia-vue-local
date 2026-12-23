# modular-emporia-vue-local

Some YAML packages I created to make https://github.com/emporia-vue-local/esphome more "modular".

Their [configuration
examples](https://emporia-vue-local.github.io/docs/tutorial/configuration/) were
long and verbose and left a lot for me to desire. These packages hide a lot of
the implementation details that I really don't want to care about so that the
configs end up looking something more like:

```yaml
esphome:
  name: my-vue

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:

packages:
  emporia_vue:
    url: https://github.com/JeffFaer/modular-emporia-vue-local
    ref: main
    files: emporia_vue.yaml
  dryer:
    url: https://github.com/JeffFaer/modular-emporia-vue-local
    ref: main
    files:
      - path: emporia_vue_clamp.yaml
        vars:
          name: "Dryer"
          input: "1"
          phase: phase_a
          multiply: 2
  water_heater:
    url: https://github.com/JeffFaer/modular-emporia-vue-local
    ref: main
    files:
      - path: emporia_vue_clamp.yaml
        vars:
          name: "Water Heater"
          input: "2"
          phase: phase_a
  basement_furnace:
    url: https://github.com/JeffFaer/modular-emporia-vue-local
    ref: main
    files:
      - path: emporia_vue_clamp.yaml
        vars:
          name: "Basement Furnace"
          input: "3"
          phase: phase_a
  attic_furnace:
    url: https://github.com/JeffFaer/modular-emporia-vue-local
    ref: main
    files:
      - path: emporia_vue_clamp.yaml
        vars:
          name: "Attic Furnace"
          input: "4"
          phase: phase_b
  garage_240:
    url: https://github.com/JeffFaer/modular-emporia-vue-local
    ref: main
    files:
      - path: emporia_vue_clamp_pair.yaml
        vars:
          name: "Garage 240"
          input1: "5"
          phase1: phase_a
          input2: "6"
```

I thought there was some small possibility someone else would find something
like this useful/interesting, so here we are.
