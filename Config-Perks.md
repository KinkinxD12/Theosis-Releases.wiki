# Perk configuration

`perks.enabled` gates the module along with `modules.perks`. World filters and Geyser fallbacks are separate from generation. `generation` limits the total count, category count, duplicates, and roll attempts. `sockets` contains generation bounds.

For each implemented `registry` ID: `enabled` controls eligibility; `min_rarity` and `categories` restrict equipment; `max_level` bounds level; `weight` controls weighted selection; `worlds_blacklist` and `dimensions_allow` restrict environments. `rarity_level_caps` and `rarity_level_weights`, when present, tune level selection by rarity. `settings` and `levels` contain ability-specific parameters, not arbitrary new effects. See [[Perks]] for each configured entry.

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `perks.yml`

```yaml
perks:
  enabled: true
  apply_to_generated_loot: true
  apply_to_mob_drops: true
  disabled_worlds: []
  geyser_compatibility:
    enabled: true
    bedrock_auto_step: true
    bedrock_smooth_single_block_step: true
    bedrock_sneak_air_movement_trigger: true
    bedrock_emulated_glide: true
    bedrock_glow_particles: true
  generation:
    max_perks_hard_cap: 6
    max_perks_by_category:
      SHIELD: 3
    prevent_duplicate_same_perk: true
    roll_attempts_per_slot: 12
  sockets:
    enabled: true
    min_sockets_cap: 0
    max_sockets_cap: 3
  registry:
    theosis:lava_walk:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 3
      weight: 10
      categories:
      - BOOTS
      worlds_blacklist: []
      dimensions_allow:
      - OVERWORLD
      - NETHER
      - END
      settings:
        radius_per_level:
          '1': 2
          '2': 4
          '3': 5
        revert_ticks: 120
        hot_floor_immunity: true
        source_lava_only: true
    theosis:step_high:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 5
      weight: 12
      categories:
      - BOOTS
      worlds_blacklist: []
      dimensions_allow:
      - OVERWORLD
      - NETHER
      - END
      settings:
        step_height_add: 0.4
      levels:
        1:
          step_height_add: 0.4
        2:
          step_height_add: 1.5
        3:
          step_height_add: 2.5
        4:
          step_height_add: 3.5
        5:
          step_height_add: 4.5
      rarity_level_caps:
        COMMON: 1
        UNCOMMON: 1
        RARE: 2
        EPIC: 3
        MYTHIC: 5
      rarity_level_weights:
        COMMON:
          1: 100
        UNCOMMON:
          1: 100
        RARE:
          1: 85
          2: 15
        EPIC:
          1: 76
          2: 22
          3: 2
        MYTHIC:
          1: 650
          2: 250
          3: 70
          4: 25
          5: 5
    theosis:torch_placer:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 12
      categories:
      - PICKAXE
      - SHOVEL
      - HOE
      - AXE
      worlds_blacklist: []
      dimensions_allow:
      - OVERWORLD
      - NETHER
      - END
      settings:
        durability_cost: 3
        require_not_sneaking: true
        consume_torch_item: false
        cooldown_ms: 500
        suppress_marked_torch_drops: true
        ignore_interactable_blocks: true
        drop_suppress_window_ms: 1500
        play_sound: true
    theosis:aqua_gills:
      enabled: true
      min_rarity: RARE
      max_level: 3
      weight: 10
      categories:
      - HELMET
      worlds_blacklist: []
      dimensions_allow:
      - OVERWORLD
      - NETHER
      - END
      settings:
        refresh_ticks: 5
        effect_duration_ticks: 300
        ambient: true
        show_particles: false
        show_icon: false
        dolphins_grace_amplifier_level_2: 0
        night_vision_amplifier_level_3: 0
    theosis:area_miner:
      enabled: true
      min_rarity: COMMON
      max_level: 25
      weight: 10
      categories:
      - PICKAXE
      - SHOVEL
      worlds_blacklist: []
      dimensions_allow:
      - OVERWORLD
      - NETHER
      - END
      settings:
        max_extra_blocks: 120
      conflicts_with:
      - theosis:flame_touch
    theosis:auto_feed:
      enabled: true
      min_rarity: EPIC
      max_level: 1
      weight: 10
      categories:
      - HELMET
      worlds_blacklist: []
      dimensions_allow:
      - OVERWORLD
      - NETHER
      - END
      settings:
        refresh_ticks: 5
        trigger_food_level: 8
        eat_cooldown_ms: 250
        include_hotbar: true
        include_offhand: true
        prefer_small_waste: true
        play_sound: true
    theosis:chest_elytra:
      enabled: true
      min_rarity: MYTHIC
      max_level: 1
      weight: 4
      categories:
      - CHESTPLATE
      settings:
        activation_mode: DOUBLE_JUMP
        refresh_ticks: 5
        cooldown_ms: 700
        pending_activation_ms: 450
        double_jump_require_airborne: true
        check_upward_velocity: false
        max_upward_velocity_to_activate: 0.25
        apply_boost_on_activate: true
        boost_forward: 0.2
        boost_up: 0.01
        play_sound: false
    theosis:nightwatch:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 10
      categories:
      - HELMET
      worlds_blacklist: []
      settings:
        refresh_ticks: 10
        remove_grace_ticks: 30
    theosis:berserker_haste:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 12
      categories:
      - SWORD
      - AXE
      worlds_blacklist: []
      settings:
        duration_ticks_level_1: 80
        duration_ticks_level_2: 80
        duration_ticks_level_3: 80
        cooldown_seconds_level_1: 12
        cooldown_seconds_level_2: 10
        cooldown_seconds_level_3: 8
        play_sound: true
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 1
          RARE: 2
          EPIC: 2
          MYTHIC: 3
    theosis:reapers_harvest:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 3
      weight: 8
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        proc_chance: 0.24
        xp_amount_level_1: 2
        xp_amount_level_2: 4
        xp_amount_level_3: 6
        require_crit: true
        play_sound: true
        cooldown_ms: 0
    theosis:executors_bounty:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 7
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        require_full_health_target: true
        double_drop_chance: 0.2
        bonus_gold_nuggets_max: 3
    theosis:blind_spot:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 7
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        behind_angle_deg: 60.0
        proc_chance: 0.25
        blindness_ticks: 60
        confusion_ticks: 80
        cooldown_ms: 6000
        play_sound: true
    theosis:venomous_veins:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 3
      weight: 9
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        proc_chance_by_level:
          1: 0.18
          2: 0.26
          3: 0.34
        poison_ticks_by_level:
          1: 100
          2: 140
          3: 180
        poison_ticks: 100
        poison_amplifier: 0
        fallback_poison_damage_per_second: 1.0
        slowness_ticks_by_level:
          1: 60
          2: 90
          3: 120
        slowness_ticks: 60
        slowness_amplifier: 0
        play_sound: true
    theosis:shattering_thrust:
      enabled: true
      min_rarity: COMMON
      max_level: 2
      weight: 9
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        bonus_damage_level_1: 1.5
        bonus_damage_level_2: 3.0
        bonus_true_damage_no_armor: 2.5
    theosis:echo_strike:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 2
      weight: 8
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        proc_chance_level_1: 0.16
        proc_chance_level_2: 0.24
        delay_ticks_level_1: 10
        delay_ticks_level_2: 8
        echo_damage_multiplier: 0.5
        play_sound: true
    theosis:gravity_well:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 6
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        hits_required: 4
        pull_radius: 4.0
        pull_strength: 0.35
        cooldown_ms: 12000
        affect_players: true
        particles: true
        play_sound: true
    theosis:gale_force:
      enabled: true
      min_rarity: EPIC
      max_level: 3
      weight: 5
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        proc_chance_level_1: 0.15
        proc_chance_level_2: 0.25
        proc_chance_level_3: 0.35
        range_level_1: 6.0
        range_level_2: 8.0
        range_level_3: 10.0
        damage_multiplier_level_1: 0.3
        damage_multiplier_level_2: 0.45
        damage_multiplier_level_3: 0.6
        knockback_level_1: 0.3
        knockback_level_2: 0.5
        knockback_level_3: 0.7
        show_actionbar: true
        particles: true
        play_sound: true
    theosis:kinetic_parry:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        window_ms: 400
        duration_ticks: 60
        speed_amplifier: 1
        haste_amplifier: 0
        cooldown_ms: 12000
        show_actionbar: true
        play_sound: true
    theosis:void_tether:
      enabled: true
      min_rarity: EPIC
      max_level: 1
      weight: 4
      categories:
      - SWORD
      worlds_blacklist: []
      settings:
        max_range: 16.0
        pull_strength: 1.15
        damage_on_pull: 2.0
        block_pull_strength: 1.4
        cooldown_ms: 14000
        show_actionbar: true
        particles: true
        play_sound: true
    theosis:enemy_sense:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 8
      categories:
      - HELMET
      allowed_roll_rarities:
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        charge_ticks: 60
        bedrock_charge_ticks: 20
        bedrock_move_tolerance: 1.25
        bedrock_radar_period_ticks: 5
        cooldown_ticks: 60
        glow_ticks: 100
        radius_level_1: 24.0
    theosis:flight_boots:
      enabled: true
      min_rarity: MYTHIC
      max_level: 1
      weight: 2
      categories:
      - BOOTS
      worlds_blacklist: []
      allowed_roll_rarities:
      - MYTHIC
      settings:
        refresh_ticks: 10
        hunger_drain_every_ticks: 1
        hunger_drain_amount: 1
        disable_allowflight_fall_y: -0.8
        disable_allowflight_min_fall_distance: 3.0
        recent_flight_window_ticks: 10
        recent_flight_fall_damage_multiplier: 0.6
        small_fall_distance_threshold: 4.0
        small_fall_extra_multiplier: 0.5
    theosis:thorns_lite:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 10
      categories:
      - CHESTPLATE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        chance_per_level:
        - 0.1
        - 0.15
        - 0.2
        damage_min: 1.0
        damage_max: 2.0
        damage_bonus_per_level: 0.0
        affect_players: true
        affect_mobs: true
        ignore_projectiles: false
        cooldown_ms: 0
        particles: true
        sound: true
    theosis:soulbound:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 6
      categories:
      - HELMET
      - CHESTPLATE
      - LEGGINGS
      - BOOTS
      - SWORD
      - AXE
      - PICKAXE
      - SHOVEL
      - HOE
      - BOW
      - CROSSBOW
      - TRIDENT
      - MACE
      - POLEARM
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      settings:
        play_sound: true
        show_actionbar: true
    theosis:flame_touch:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      conflicts_with:
      - theosis:area_miner
      categories:
      - PICKAXE
      - SHOVEL
      - AXE
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      settings:
        play_sound: true
        particles: true
        ignore_if_silk_touch: false
    theosis:fire_ward:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 3
      weight: 8
      categories:
      - CHESTPLATE
      - LEGGINGS
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      - MYTHIC
      rarity_level_ranges:
        UNCOMMON:
          min: 1
          max: 1
        RARE:
          min: 1
          max: 1
        EPIC:
          min: 2
          max: 2
        MYTHIC:
          min: 2
          max: 3
      settings:
        level1_damage_multiplier: 0.85
        level2_damage_multiplier: 0.75
        level3_damage_multiplier: 0.65
        level1_burn_tick_reduction_pct: 25
        level2_burn_tick_reduction_pct: 50
        level3_burn_tick_reduction_pct: 75
        play_sound: false
        worlds_blacklist: []
    theosis:clarity:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 8
      categories:
      - HELMET
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      rarity_level_ranges:
        COMMON:
          min: 1
          max: 1
        UNCOMMON:
          min: 1
          max: 1
        RARE:
          min: 3
          max: 3
        EPIC:
          min: 2
          max: 2
      settings:
        resistance_amplifier: 0
        level1_duration_ticks: 60
        level2_duration_ticks: 80
        level3_duration_ticks: 100
        level1_cooldown_ms: 12000
        level2_cooldown_ms: 10000
        level3_cooldown_ms: 8000
        particles: true
        play_sound: true
        worlds_blacklist: []
    theosis:crit_axe:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 7
      categories:
      - AXE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      - MYTHIC
      rarity_level_ranges:
        COMMON:
          min: 1
          max: 1
        UNCOMMON:
          min: 1
          max: 1
        RARE:
          min: 2
          max: 2
        EPIC:
          min: 2
          max: 2
        MYTHIC:
          min: 3
          max: 3
      settings:
        level1_crit_chance_min: 8
        level1_crit_chance_max: 18
        level2_crit_chance_min: 10
        level2_crit_chance_max: 24
        level3_crit_chance_min: 12
        level3_crit_chance_max: 30
        level1_crit_damage_min: 45
        level1_crit_damage_max: 120
        level2_crit_damage_min: 70
        level2_crit_damage_max: 180
        level3_crit_damage_min: 100
        level3_crit_damage_max: 280
        crit_damage_hard_cap: 400
        pvp_max_extra_multiplier: 0.5
        damage_roll_bias_power: 5.0
        particles: true
        sound: true
        worlds_blacklist: []
    theosis:max_health:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 10
      categories:
      - HELMET
      - CHESTPLATE
      - LEGGINGS
      - BOOTS
      worlds_blacklist: []
      settings:
        refresh_ticks: 20
        debug_logs: false
        total_hearts_hard_cap: 20.0
        piece_hearts_hard_cap: 5.0
        level_bonus_hearts: 0.0
        rarity_hearts:
          COMMON:
            min: 2.0
            max: 2.0
          UNCOMMON:
            min: 2.0
            max: 4.0
          RARE:
            min: 2.0
            max: 6.0
          EPIC:
            min: 4.0
            max: 6.0
          MYTHIC:
            min: 2.0
            max: 8.0
    theosis:harvester:
      enabled: true
      min_rarity: RARE
      max_level: 2
      weight: 8
      categories:
      - HOE
      worlds_blacklist: []
      settings:
        shift_disables: true
        include_center: true
        auto_replant: true
        max_break: 12
        radius_per_level:
          1: 1
          2: 2
        allowed_rarities:
        - RARE
    theosis:lifesteal_absorb:
      enabled: true
      min_rarity: COMMON
      max_level: 4
      weight: 9
      categories:
      - SWORD
      - AXE
      - TRIDENT
      - MACE
      - POLEARM
      worlds_blacklist: []
      settings:
        max_absorption_hearts_cap: 10.0
        max_proc_hearts_cap: 4.0
        min_proc_hearts: 0.5
        feedback:
          actionbar: true
          particles: true
          sound: true
        absorption_decay:
          enabled: true
          tick_rate: 20
          hearts_per_tick: 99.0
          grace_ms_after_proc: 7000
        level1_proc_chance_min: 18
        level1_proc_chance_max: 28
        level1_steal_pct_min: 4.0
        level1_steal_pct_max: 7.0
        level2_proc_chance_min: 22
        level2_proc_chance_max: 34
        level2_steal_pct_min: 6.0
        level2_steal_pct_max: 10.0
        level3_proc_chance_min: 26
        level3_proc_chance_max: 40
        level3_steal_pct_min: 8.0
        level3_steal_pct_max: 14.0
        level4_proc_chance_min: 30
        level4_proc_chance_max: 46
        level4_steal_pct_min: 10.0
        level4_steal_pct_max: 18.0
    theosis:lightweight:
      enabled: true
      min_rarity: COMMON
      max_level: 2
      weight: 10
      categories:
      - PICKAXE
      - SHOVEL
      - HOE
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      settings:
        chance_by_level:
          '1': 0.25
          '2': 0.4
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 1
          RARE: 2
    theosis:reflect_projectiles:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - SHIELD
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      settings:
        cooldown_ticks: 40
        velocity_mult: 1.0
        durability_cost:
          enabled: true
          percent_of_max: 0.02
          min_damage: 1
          max_damage_per_proc: 8
    theosis:shield_bash:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 8
      categories:
      - SHIELD
      worlds_blacklist: []
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      - MYTHIC
      settings:
        cooldown_ticks: 80
        stun_ticks: 10
        range: 3.0
        cone_deg: 80.0
        knockback: 0.9
        durability_cost:
          enabled: true
          percent_of_max: 0.02
          min_damage: 1
          max_damage_per_proc: 8
    theosis:ward_aura:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 7
      categories:
      - SHIELD
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - RARE
      - MYTHIC
      settings:
        tick_period: 10
        radius: 4.0
        resistance_amp: 0
        give_ticks: 40
        durability_cost:
          enabled: true
          percent_of_max: 0.02
          min_damage: 1
          every_ticks_while_active: 40
          max_damage_per_tick: 4
    theosis:fortress_step:
      enabled: true
      min_rarity: COMMON
      max_level: 2
      weight: 8
      categories:
      - SHIELD
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      incompatible_with:
      - theosis:shield_bash
      - theosis:last_stand
      settings:
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 1
          RARE: 2
          EPIC: 2
        tick_period: 5
        knockback_resist_by_level:
          '1': 0.25
          '2': 0.4
        move_speed_bonus_by_level:
          '1': 0.3
          '2': 0.7
    theosis:endurance_mount:
      enabled: true
      min_rarity: UNCOMMON
      max_rarity: EPIC
      weight: 12
      categories:
      - HORSE_ARMOR
      exclusive_group: mount_signature
      worlds_blacklist: []
      settings:
        tick_interval: 10
        regen_level: 1
        cancel_fall_damage: true
    theosis:war_mount:
      enabled: true
      min_rarity: COMMON
      max_rarity: RARE
      weight: 14
      categories:
      - HORSE_ARMOR
      exclusive_group: mount_signature
    theosis:pegasus_mount:
      enabled: true
      min_rarity: MYTHIC
      max_rarity: MYTHIC
      max_level: 1
      weight: 4
      categories:
      - HORSE_ARMOR
      exclusive_group: mount_signature
      worlds_blacklist: []
      allowed_roll_rarities:
      - MYTHIC
      settings:
        tick_interval: 1
        jump_boost: 1.2
        repeat_jump_boost: 1.15
        down_speed: 0.25
        air_accel: 0.9
        max_horizontal_speed: 5.4
        flight:
          double_jump_window_ms: 450
          min_horse_health_left: 4.0
          relaunch_cooldown_ticks: 100
          startup_grace_ticks: 40
          drain_every_ticks: 20
          drain_health_base: 1.0
          drain_health_sprinting: 2.0
          fatigue_step_seconds: 4
          fatigue_extra_per_step: 0.5
    theosis:gravity_crush:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 8
      categories:
      - MACE
      worlds_blacklist: []
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      exclusive_group: mace_signature
      settings:
        radius: 4.0
        pull_strength: 0.35
        slow_ticks: 40
        slow_amp: 1
        cooldown_ticks: 80
        require_vanilla_crit: true
    theosis:guard_break:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 8
      categories:
      - MACE
      worlds_blacklist: []
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      exclusive_group: mace_signature
      settings:
        cooldown_threshold: 0.95
        slow_amp: 1
        weak_amp: 1
        duration_ticks: 60
    theosis:overheat:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 8
      categories:
      - MACE
      worlds_blacklist: []
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      exclusive_group: mace_signature
      settings:
        hits_required: 3
        time_window_ticks: 120
        buff_ticks: 80
        buff_damage_mult: 1.2
        buff_attack_speed_mult: 1.1
        burn_ticks: 40
        cooldown_ticks: 160
    theosis:hemorrhage:
      enabled: true
      min_rarity: RARE
      max_level: 3
      weight: 8
      categories:
      - BOW
      worlds_blacklist: []
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      settings:
        proc_chance_by_level:
          '1': 0.2
          '2': 0.3
          '3': 0.4
        tick_period_ticks: 20
        duration_ticks_by_level:
          '1': 60
          '2': 80
          '3': 100
        damage_per_tick_by_level:
          '1': 0.5
          '2': 0.75
          '3': 1.0
        max_stacks: 2
        refresh_instead_of_stack: false
    theosis:splitshot:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 3
      weight: 8
      categories:
      - BOW
      worlds_blacklist: []
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      - MYTHIC
      settings:
        cooldown_ticks: 8
        arrows_by_level:
          '1': 2
          '2': 3
          '3': 4
        spread_deg:
          '1': 5.0
          '2': 8.0
          '3': 11.0
        main_arrow_damage_mult: 1.0
        extra_arrow_damage_mult: 0.65
        extra_arrow_velocity_mult: 1.0
        extra_inaccuracy: 0.4
        consume_only_one_arrow: true
    theosis:quiver_mastery:
      enabled: true
      min_rarity: EPIC
      max_level: 3
      weight: 6
      categories:
      - BOW
      worlds_blacklist: []
      allowed_roll_rarities:
      - EPIC
      - MYTHIC
      settings:
        save_ammo_chance_by_level:
          '1': 0.35
          '2': 0.6
          '3': 0.85
        works_with_normal: true
        works_with_spectral: true
        works_with_tipped: true
    theosis:hunters_aim:
      enabled: true
      min_rarity: RARE
      max_level: 2
      weight: 7
      categories:
      - BOW
      worlds_blacklist: []
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      settings:
        require_full_draw: true
        mobs_only: true
        tick_period: 1
        max_assist_range_by_level:
          '1': 30.0
          '2': 42.0
        assist_cone_deg_by_level:
          '1': 28.0
          '2': 42.0
        steering_strength_by_level:
          '1': 0.95
          '2': 1.6
        play_shot_sound: false
        show_tracking_particles: false
    theosis:hawk_eye:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 2
      weight: 8
      categories:
      - BOW
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      settings:
        tick_period: 1
        activate_after_draw_ticks: 8
        fake_zoom_night_vision: true
        apply_slowness: true
        mobs_only: true
        while_aiming_slowness_amp_by_level:
          '1': 1
          '2': 2
        show_target_glow_by_level:
          '1': false
          '2': true
        max_mark_range_by_level:
          '1': 20.0
          '2': 28.0
    theosis:swiftstep:
      enabled: true
      min_rarity: COMMON
      max_level: 2
      weight: 9
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - EPIC
      settings:
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 1
          EPIC: 2
        movement_speed_scalar_by_level:
          '1': 0.2
          '2': 0.4
        refresh_ticks: 20
    theosis:paso_agil:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 8
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - RARE
      - EPIC
      settings:
        ignore_hunger_loss_chance: 0.4
    theosis:enderblock:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 8
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - MYTHIC
      settings:
        damage_cancel_window_ms: 1500
    theosis:light_step:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 8
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      - MYTHIC
      settings:
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 1
          RARE: 2
          EPIC: 2
          MYTHIC: 3
        player_muffle_radius: 10.0
        player_muffle_every_ms: 220
        player_muffle_volume_by_level:
          '1': 0.18
          '2': 0.12
        sculk_ignore_chance_level3: 1.0
    theosis:herbal_ward:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      settings: {}
    theosis:swift_leggings:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      settings:
        speed_scalar: 0.05
        combat_tag_seconds: 8
        refresh_ticks: 20
    theosis:sturdy_grip:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - PICKAXE
      - SHOVEL
      - AXE
      - HOE
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      settings:
        reduce_percent: 0.05
    theosis:campfire_spirit:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - CHESTPLATE
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      settings:
        tick_period: 20
        campfire_radius_blocks: 8
        heal_hearts_per_proc: 1.0
        cooldown_ms: 8000
        combo_heal_multiplier: 1.75
        combo_cooldown_multiplier: 0.65
    theosis:iron_stomach:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - HELMET
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      settings:
        extra_saturation: 0.5
    theosis:quick_hands:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - SHOVEL
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      settings:
        haste_amp: 0
        haste_ticks: 10
    theosis:spring_legs:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 10
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      settings:
        refresh_ticks: 10
        cooldown_ms: 6000
        hunger_cost: 1
        jump_up: 0.8
        jump_forward: 0.25
    theosis:second_wind:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - LEGGINGS
      worlds_blacklist: []
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      settings:
        trigger_health_pct: 0.25
        cooldown_ms: 90000
        speed_ticks: 60
        regen_ticks: 60
        speed_amp: 0
        regen_amp: 0
    theosis:guard_breaker:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 6
      categories:
      - AXE
      - MACE
      worlds_blacklist: []
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      settings:
        proc_chance: 0.25
        cooldown_ms: 2500
        shield_cooldown_ticks: 40
        knockback: 0.35
    theosis:vacuum_pop:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 10
      categories:
      - PICKAXE
      - SHOVEL
      - AXE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        proc_chance: 0.2
        radius: 3.5
        cooldown_ms: 1000
        affect_items: true
        affect_xp: true
        play_sound: true
        particles: true
    theosis:rhythm_miner:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 8
      categories:
      - PICKAXE
      - SHOVEL
      - AXE
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        blocks_required: 8
        window_ms: 4000
        duration_ticks: 100
        haste_amplifier: 1
        cooldown_ms: 10000
        play_sound: true
        particles: true
        show_actionbar: true
    theosis:prospector_ping:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - PICKAXE
      - SHOVEL
      - AXE
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        proc_chance: 0.15
        search_radius: 6
        cooldown_ms: 900
        play_sound: true
        particles: true
        show_actionbar: true
    theosis:dura_negate:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 10
      categories:
      - PICKAXE
      - SHOVEL
      - AXE
      - HOE
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        play_sound: true
        show_actionbar: false
    theosis:tool_affinity:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - PICKAXE
      - SHOVEL
      - AXE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        axe:
          sapling_chance: 0.4
          apple_chance: 0.3
          play_sound: true
        shovel:
          flint_chance: 0.6
          play_sound: true
        pickaxe:
          extra_cobble_chance: 0.2
          mini_xp_chance: 0.3
          mini_xp_amount: 1
          play_sound: true
    theosis:knockback_brace:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - CHESTPLATE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        refresh_ticks: 20
        knockback_resistance: 0.45
    theosis:threat_ping:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - CHESTPLATE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        glowing_ticks: 60
        cooldown_ms: 8000
        affect_players: true
        affect_mobs: true
        play_sound: true
        show_actionbar: true
    theosis:harpoon_tug:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 8
      categories:
      - TRIDENT
      - POLEARM
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        proc_chance: 1.0
        pull_strength: 1.15
        slow_ticks: 40
        slow_amplifier: 1
        cooldown_ms: 1000
        affect_players: true
        affect_mobs: true
        play_sound: true
        particles: true
    theosis:glancing_plate:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 8
      categories:
      - CHESTPLATE
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        damage_multiplier: 0.8
        cooldown_ms: 10000
        reduce_knockback: false
        knockback_multiplier: 0.65
        play_sound: true
        show_actionbar: true
    theosis:adrenal_pulse:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - CHESTPLATE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        health_threshold_pct: 0.4
        speed_ticks: 40
        speed_amplifier: 0
        cooldown_ms: 35000
        play_sound: true
        show_actionbar: true
    theosis:cleanse_stitch:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - CHESTPLATE
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        refresh_ticks: 20
        cooldown_ms: 30000
        play_sound: true
        show_actionbar: true
    theosis:mark_prey:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        proc_chance: 0.25
        glowing_ticks: 60
        cooldown_ms: 10000
        affect_players: false
        affect_mobs: true
        play_sound: true
        show_actionbar: true
    theosis:wet_work:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        speed_ticks: 20
        speed_amplifier: 0
        cooldown_ms: 8000
        play_sound: true
        show_actionbar: true
    theosis:tendon_nick:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        proc_chance: 0.2
        weakness_ticks: 40
        weakness_amplifier: 0
        cooldown_ms: 8000
        affect_players: false
        affect_mobs: true
        play_sound: true
        show_actionbar: true
    theosis:ricochet_recall:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        proc_chance: 0.2
        cooldown_ms: 12000
        play_sound: true
        show_actionbar: true
    theosis:lunge:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 8
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        bonus_damage: 2.0
        dash_strength: 1.05
        max_vertical_boost: 0.18
        cooldown_ms: 1000
        play_sound: true
        particles: true
        show_actionbar: true
    theosis:keep_distance:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 9
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        max_distance: 2.0
        horizontal_knockback: 0.55
        vertical_boost: 0.1
        cooldown_ms: 3000
        play_sound: true
        particles: true
        show_actionbar: true
    theosis:precise_strike:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        no_damage_window_ms: 3000
        bonus_damage: 1.0
        cooldown_ms: 8000
        play_sound: true
        particles: true
        show_actionbar: true
    theosis:piercing_tip:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 8
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        hits_required: 4
        bonus_damage_vs_armor: 1.0
        require_target_armor: true
        cooldown_ms: 10000
        play_sound: true
        particles: true
    theosis:parry_step:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - TRIDENT
      - POLEARM
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        parry_window_ms: 500
        damage_multiplier: 0.85
        knockback_strength: 0.45
        affect_projectiles: true
        cooldown_ms: 18000
        play_sound: true
        particles: true
    theosis:impale:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 6
      categories:
      - TRIDENT
      - POLEARM
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      settings:
        proc_chance: 0.2
        bleed_ticks: 3
        bleed_damage: 1.0
        interval_ticks: 20
        affect_players: false
        affect_mobs: true
        cooldown_ms: 14000
        play_sound: true
        particles: true
    theosis:aqua_lance:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        bonus_damage: 1.0
        cooldown_ms: 9000
        play_sound: true
        particles: true
    theosis:hunters_mark:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - TRIDENT
      - POLEARM
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        mark_window_ms: 6000
        proc_chance: 0.14
        looting_bonus_proc_chance_per_level: 0.05
        max_proc_chance: 0.28
        bonus_multiplier_base: 1.0
        bonus_multiplier_per_looting_level: 0.1
        play_sound: true
        particles: true
    theosis:reel_step:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - TRIDENT
      - POLEARM
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        proc_chance: 0.22
        target_pull_strength: 0.2
        player_backstep_strength: 0.18
        cooldown_ms: 5000
        play_sound: true
        particles: true
    theosis:anchor_plate:
      enabled: true
      min_rarity: UNCOMMON
      max_level: 1
      weight: 7
      categories:
      - CHESTPLATE
      allowed_roll_rarities:
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        refresh_ticks: 2
        protect_window_ms: 3000
        play_sound: true
        particles: true
    theosis:abyssal_ward:
      enabled: true
      min_rarity: MYTHIC
      max_level: 1
      weight: 3
      categories:
      - HELMET
      allowed_roll_rarities:
      - MYTHIC
      worlds_blacklist: []
      settings:
        refresh_ticks: 5
        play_sound: true
        particles: true
    theosis:seismic_slam:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 7
      categories:
      - MACE
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      exclusive_group: mace_signature
      settings:
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 1
          RARE: 2
          EPIC: 2
          MYTHIC: 3
        min_fall_distance: 1.5
        cooldown_ms: 6000
        affect_players: false
        affect_mobs: true
        play_sound: true
        particles: true
        shockwave_radius_by_level:
          '1': 2.5
          '2': 3.5
          '3': 4.5
        splash_damage_by_level:
          '1': 1.5
          '2': 2.5
          '3': 3.5
        knockback_by_level:
          '1': 0.4
          '2': 0.55
          '3': 0.75
    theosis:pressure_point:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 7
      categories:
      - TRIDENT
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        bonus_damage: 1.0
        require_negative_effect: true
        cooldown_ms: 5000
        play_sound: true
        particles: true
    theosis:windstep:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 8
      categories:
      - BOOTS
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        trigger_fall_distance: 3.0
        full_negate_max_distance: 7.0
        large_fall_damage_multiplier: 0.6
        speed_ticks: 40
        speed_amplifier: 0
        cooldown_ms: 10000
        play_sound: true
        particles: true
    theosis:deep_focus:
      enabled: true
      min_rarity: EPIC
      max_level: 1
      weight: 5
      categories:
      - HELMET
      allowed_roll_rarities:
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      settings:
        refresh_ticks: 5
        warden_damage_multiplier: 0.75
        play_sound: true
        particles: true
    theosis:martial_whirlwind:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 3
      categories:
      - POLEARM
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      exclusive_group: polearm_active_shift_right_click
      settings:
        cooldown_ms: 35000
        radius: 3.0
        damage: 6.0
        knockback: 1.25
        affect_players: true
        particles: true
        play_sound: true
        show_cooldown_message: true
    theosis:warsteed:
      enabled: true
      min_rarity: RARE
      max_level: 1
      weight: 3
      categories:
      - POLEARM
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      exclusive_group: polearm_active_shift_right_click
      settings:
        cooldown_ms: 40000
        duration_ticks: 600
        speed_multiplier: 1.3
        melee_damage_multiplier: 1.2
        particles: true
        play_sound: true
        show_cooldown_message: true
    theosis:storm_javelin:
      enabled: true
      min_rarity: RARE
      max_level: 3
      weight: 4
      categories:
      - POLEARM
      exclusive_group: polearm_active_shift_right_click
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      settings:
        rarity_level_caps:
          RARE: 1
          EPIC: 2
          MYTHIC: 3
        cooldown_ms_level_1: 30000
        cooldown_ms_level_2: 28000
        cooldown_ms_level_3: 25000
        damage_level_1: 5.0
        damage_level_2: 7.0
        damage_level_3: 9.0
        radius_level_1: 1.5
        radius_level_2: 2.2
        radius_level_3: 3.0
        range_level_1: 10.0
        range_level_2: 13.0
        range_level_3: 16.0
        strikes_level_1: 4
        strikes_level_2: 6
        strikes_level_3: 8
        minimum_cooldown_ms: 750
        max_range_cap: 24.0
        max_radius_cap: 6.0
        max_strikes_cap: 8
        visual_lightning: true
        affect_players: true
        particles: true
        play_sound: true
        show_cooldown_message: true
    theosis:piercing_gale:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 9
      categories:
      - POLEARM
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 2
          RARE: 3
        chance_level_1: 0.12
        chance_level_2: 0.18
        chance_level_3: 0.25
        secondary_damage_multiplier_level_1: 0.35
        secondary_damage_multiplier_level_2: 0.45
        secondary_damage_multiplier_level_3: 0.55
        line_range_level_1: 3.0
        line_range_level_2: 4.0
        line_range_level_3: 5.0
        line_width: 0.85
        affect_players: false
        particles: true
        play_sound: true
    theosis:thunder_charge:
      enabled: true
      min_rarity: RARE
      max_level: 3
      weight: 5
      categories:
      - POLEARM
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      settings:
        rarity_level_caps:
          RARE: 1
          EPIC: 2
          MYTHIC: 3
        hits_required: 5
        damage_level_1: 4.0
        damage_level_2: 6.0
        damage_level_3: 8.0
        radius_level_1: 1.5
        radius_level_2: 2.2
        radius_level_3: 3.0
        affect_players: true
        particles: true
        play_sound: true
        show_charge_actionbar: true
    theosis:foragers_spear:
      enabled: true
      min_rarity: COMMON
      max_level: 3
      weight: 8
      categories:
      - POLEARM
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      worlds_blacklist: []
      settings:
        rarity_level_caps:
          COMMON: 1
          UNCOMMON: 2
          RARE: 3
        chance_level_1: 0.12
        chance_level_2: 0.18
        chance_level_3: 0.25
        fishing_chance_level_1: 0.1
        fishing_chance_level_2: 0.15
        fishing_chance_level_3: 0.22
        max_extra_items_per_kill: 3
        max_extra_items_per_fish: 1
        allow_fishing_bonus: true
        check_offhand: true
        play_sound: true
        duplicate_materials:
        - BEEF
        - PORKCHOP
        - CHICKEN
        - MUTTON
        - RABBIT
        - COD
        - SALMON
        - TROPICAL_FISH
        - PUFFERFISH
        - LEATHER
        - RABBIT_HIDE
        - RABBIT_FOOT
        - FEATHER
        - WHITE_WOOL
        - BLACK_WOOL
        - BROWN_WOOL
        - GRAY_WOOL
        - LIGHT_GRAY_WOOL
        - INK_SAC
        - GLOW_INK_SAC
        - SCUTE
        allowed_mobs:
        - COW
        - PIG
        - CHICKEN
        - SHEEP
        - RABBIT
        - GOAT
        - MOOSHROOM
        - COD
        - SALMON
        - TROPICAL_FISH
        - PUFFERFISH
        - SQUID
        - GLOW_SQUID
        - TURTLE
    theosis:guardian_thrust:
      enabled: true
      min_rarity: RARE
      max_level: 3
      weight: 5
      categories:
      - POLEARM
      allowed_roll_rarities:
      - RARE
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      settings:
        rarity_level_caps:
          RARE: 1
          EPIC: 2
          MYTHIC: 3
        cooldown_ms_level_1: 22000
        cooldown_ms_level_2: 18000
        cooldown_ms_level_3: 14000
        damage_reduction_level_1: 0.18
        damage_reduction_level_2: 0.24
        damage_reduction_level_3: 0.3
        radius_level_1: 2.5
        radius_level_2: 3.2
        radius_level_3: 4.0
        knockback_level_1: 0.9
        knockback_level_2: 1.15
        knockback_level_3: 1.4
        affect_players: false
        max_radius_cap: 6.0
        particles: true
        play_sound: true
    theosis:beacon_point:
      enabled: true
      min_rarity: EPIC
      max_level: 2
      weight: 3
      exclusive_group: polearm_active_shift_right_click
      categories:
      - POLEARM
      allowed_roll_rarities:
      - EPIC
      - MYTHIC
      worlds_blacklist: []
      settings:
        rarity_level_caps:
          EPIC: 1
          MYTHIC: 2
        mark_duration_ms_level_1: 45000
        mark_duration_ms_level_2: 70000
        cooldown_ms_level_1: 60000
        cooldown_ms_level_2: 30000
        prevent_use_in_recent_combat: true
        recent_combat_seconds: 10
        recent_combat_players_only: false
        play_sound: true
    theosis:cave_light:
      enabled: true
      min_rarity: COMMON
      max_level: 1
      weight: 7
      categories:
      - POLEARM
      allowed_roll_rarities:
      - COMMON
      - UNCOMMON
      - RARE
      - EPIC
      worlds_blacklist: []
      settings:
        light_level: 11
        refresh_ticks: 12
        only_dark_places: true
        max_existing_light: 8
        check_offhand: false
    theosis:voidpiercer:
      enabled: true
      min_rarity: MYTHIC
      max_level: 1
      weight: 2
      categories:
      - POLEARM
      allowed_roll_rarities:
      - MYTHIC
      worlds_blacklist: []
      exclusive_group: polearm_active_shift_right_click
      settings:
        cooldown_ms: 12000
        end_only: true
        trigger_left_click: true
        trigger_right_click: true
        pearl_velocity: 3.5
        pearl_upward_bonus: 0.05
        pearl_max_y_velocity: 1.35
        void_protection_ms: 5000
        void_damage_multiplier: 0.0
        void_push_up: true
        particles: true
        play_sound: true
```
