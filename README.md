# Mymods
package com.example.mymod;

import net.fabricmc.api.ModInitializer;
import net.fabricmc.fabric.api.client.keybinding.v1.KeyBindingHelper;
import net.fabricmc.fabric.api.event.lifecycle.v1.ServerTickEvents;
import net.minecraft.client.option.KeyBinding;
import net.minecraft.client.util.InputUtil;
import net.minecraft.item.ItemStack;
import net.minecraft.item.Items;
import net.minecraft.server.network.ServerPlayerEntity;
import org.lwjgl.glfw.GLFW;

public class MyMod implements ModInitializer {

    public static KeyBinding dropKey;

    @Override
    public void onInitialize() {

        System.out.println("Мод запущен!");

        // Кнопка R
        dropKey = KeyBindingHelper.registerKeyBinding(new KeyBinding(
                "key.mymod.drop",
                InputUtil.Type.KEYSYM,
                GLFW.GLFW_KEY_R,
                "category.mymod"
        ));

        ServerTickEvents.END_SERVER_TICK.register(server -> {

            while (dropKey.wasPressed()) {

                for (ServerPlayerEntity player : server.getPlayerManager().getPlayerList()) {

                    dropAll(player, Items.STONE);
                    dropAll(player, Items.COBBLESTONE);
                    dropAll(player, Items.ANDESITE);
                    dropAll(player, Items.DIORITE);
                }
            }
        });
    }

    private void dropAll(ServerPlayerEntity player, net.minecraft.item.Item item) {

        for (int i = 0; i < player.getInventory().size(); i++) {

            ItemStack stack = player.getInventory().getStack(i);

            if (stack.getItem() == item) {

                // выбрасываем весь стак
                player.dropItem(stack.copy(), true);

                // очищаем слот
                player.getInventory().setStack(i, ItemStack.EMPTY);
            }
        }
    }
}
