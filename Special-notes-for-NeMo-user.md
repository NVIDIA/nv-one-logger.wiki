## Case 1: When using NeMo `GPTModel` to customize your model class

### Applied users

NeMo `main` and `25.09`, `25.11` NeMo containers.

### Instructions

 `nv-one-logger` 2.3.1+ as dependency of NeMo results in `nemo.lightning.callback_group` is customized. 
This customization requires the explicit call of `CallbackGroup.get_instance().update_config()` to initialize the configuration of `OneLoggerNeMoCallback` even you do not use `nv-one-logger`.

### Example failure
```
nv_one_logger.core.exceptions.OneLoggerError: Training telemetry config must be set before the start of training. See the api for TrainingTelemetryProvider.set_training_telemetry_config for more details.
```