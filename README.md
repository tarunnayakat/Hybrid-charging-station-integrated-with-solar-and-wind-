# Hybrid-charging-station-integrated-with-solar-and-wind-

% Create new model
model = 'HybridChargingStation';
new_system(model);
open_system(model);

% Add PV subsystem
add_block('powerlib/Elements/PV Array', [model '/PV Array']);
add_block('powerlib/Power Electronics/Boost Converter', [model '/PV Boost']);
add_block('simulink/Commonly Used Blocks/Bus Creator', [model '/Bus Creator']);

% Add Wind subsystem
add_block('powerlib/Renewable Energy/Wind Turbine', [model '/Wind Turbine']);
add_block('powerlib/Power Electronics/Universal Bridge', [model '/Rectifier']);

% Add DC Bus
add_block('simulink/Commonly Used Blocks/Integrator', [model '/DC Bus Capacitor']);

% Add Battery with Bi-directional Converter
add_block('powerlib/Sources/Battery', [model '/Battery']);
add_block('powerlib/Power Electronics/Bidirectional DC-DC Converter', [model '/BiDir Converter']);

% Add Inverter for grid
add_block('powerlib/Power Electronics/Universal Bridge', [model '/Inverter']);

% Add EV Charger (DC fast charger)
add_block('powerlib/Power Electronics/DC-DC Converter', [model '/EV Charger']);

save_system(model);
