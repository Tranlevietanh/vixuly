################################################################################
# Automatically-generated file. Do not edit!
# Toolchain: GNU Tools for STM32 (13.3.rel1)
################################################################################

-include ../makefile.init

RM := rm -rf

# All of the sources participating in the build are defined here
-include sources.mk
-include Drivers/STM32F1xx_HAL_Driver/Src/subdir.mk
-include Core/Startup/subdir.mk
-include Core/Src/subdir.mk
-include objects.mk

ifneq ($(MAKECMDGOALS),clean)
ifneq ($(strip $(S_DEPS)),)
-include $(S_DEPS)
endif
ifneq ($(strip $(S_UPPER_DEPS)),)
-include $(S_UPPER_DEPS)
endif
ifneq ($(strip $(C_DEPS)),)
-include $(C_DEPS)
endif
endif

-include ../makefile.defs

OPTIONAL_TOOL_DEPS := \
$(wildcard ../makefile.defs) \
$(wildcard ../makefile.init) \
$(wildcard ../makefile.targets) \


BUILD_ARTIFACT_NAME := Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334
BUILD_ARTIFACT_EXTENSION := elf
BUILD_ARTIFACT_PREFIX :=
BUILD_ARTIFACT := $(BUILD_ARTIFACT_PREFIX)$(BUILD_ARTIFACT_NAME)$(if $(BUILD_ARTIFACT_EXTENSION),.$(BUILD_ARTIFACT_EXTENSION),)

# Add inputs and outputs from these tool invocations to the build variables 
EXECUTABLES += \
Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.elf \

MAP_FILES += \
Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.map \

SIZE_OUTPUT += \
default.size.stdout \

OBJDUMP_LIST += \
Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.list \


# All Target
all: main-build

# Main-build Target
main-build: Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.elf secondary-outputs

# Tool invocations
Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.elf Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.map: $(OBJS) $(USER_OBJS) C:\Users\VBK\ computer\STM32CubeIDE\workspace_1.18.1\new_vi_xu_ly\STM32F103C8TX_FLASH.ld makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-gcc -o "Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.elf" @"objects.list" $(USER_OBJS) $(LIBS) -mcpu=cortex-m3 -T"C:\Users\VBK computer\STM32CubeIDE\workspace_1.18.1\new_vi_xu_ly\STM32F103C8TX_FLASH.ld" --specs=nosys.specs -Wl,-Map="Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.map" -Wl,--gc-sections -static --specs=nano.specs -mfloat-abi=soft -mthumb -Wl,--start-group -lc -lm -Wl,--end-group
	@echo 'Finished building target: $@'
	@echo ' '

default.size.stdout: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-size  $(EXECUTABLES)
	@echo 'Finished building: $@'
	@echo ' '

Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.list: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objdump -h -S $(EXECUTABLES) > "Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.list"
	@echo 'Finished building: $@'
	@echo ' '

# Other Targets
clean:
	-$(RM) Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.elf Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.list Tran_Le_Viet_Anh_20223756_Nguyen_Duy_Hai_Nam_20224334.map default.size.stdout
	-@echo ' '

secondary-outputs: $(SIZE_OUTPUT) $(OBJDUMP_LIST)

fail-specified-linker-script-missing:
	@echo 'Error: Cannot find the specified linker script. Check the linker settings in the build configuration.'
	@exit 2

warn-no-linker-script-specified:
	@echo 'Warning: No linker script specified. Check the linker settings in the build configuration.'

.PHONY: all clean dependents main-build fail-specified-linker-script-missing warn-no-linker-script-specified

-include ../makefile.targets
