#How to Further Develop the Casters Plugin

###Setting Up the Project in Eclipse
- Those who wish to add on to the project should have the latest version of the Eclipse Java (EE) IDE along with the latest versions of java.
- From there, download the project files and export the overarching folder into the destined directory.
- Inside Eclipse, navigate to the directory and choose the project and import it into the workspace/solution.

###Changing Classes/Races/Jobs
- In order to change classes, you must navigate to the Main.java file within the project.
- From there, all classes at the start of line ~200, races start at ~400, and jobs at ~450.
- Individuals can change the name, description, base statistics, what armor the class can wear, what tools the class can use, how much damage the class does, and the casts/skills/abilities the class has.
    
     Type paladin = new Type("Paladin", "Description");
     paladin.setStrength(1);
     paladin.setConstitution(1);
     paladin.setDexterity(1);
     paladin.setIntellect(1);
     paladin.setWisdom(1);
     paladin.getArmor().add(Material.DIAMOND_HELMET);
     paladin.getArmor().add(Material.DIAMOND_CHESTPLATE);
     paladin.getArmor().add(Material.DIAMOND_LEGGINGS);
     paladin.getArmor().add(Material.DIAMOND_BOOTS);
     paladin.getWeapon().put(Material.SHIELD, 3);
     paladin.getWeapon().put(Material.DIAMOND_SWORD, 5);
     paladin.getWeapon().put(Material.IRON_SWORD, 4);
     paladin.getWeapon().put(Material.GOLD_SWORD, 3);
     paladin.getWeapon().put(Material.STONE_SWORD, 2);
     paladin.getWeapon().put(Material.WOOD_SWORD, 1);
     paladin.getCasts().put("Reflect", 1);
     paladin.getCasts().put("Bandage", 1);
