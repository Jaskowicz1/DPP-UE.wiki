# Registering Slash Commands

Commands are an essential part to a bot! You can register one at a time, or multiple in an array!

**NOTE: Currently, bots can only bulk register commands globally.**

This is how you register a single command at a time.

![register_slashcommand_one](https://github.com/Jaskowicz1/DPP-UE/assets/46899449/60d5de7b-5a60-4742-84a8-a0cdcdd980a0)

This is how you register multiple slash commands at once!

![register_slashcommand_multiple](https://github.com/Jaskowicz1/DPP-UE/assets/46899449/478ca08c-7003-4f6e-a34c-2767b62899ee)

Once you call `Start Bot`, your commands will be registered in the on_ready event.

**NOTE: This page is subject to change. Eventually, you will need to register your commands inside the `on_ready` event, rather than DPP-UE doing it for you.**