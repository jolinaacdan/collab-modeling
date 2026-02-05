  public String getItemDetails() {
        return "Menu item available: " + itemName;
    }
    
    public String identify() {
        return "I am the MenuItem class. I store information about food or drinks in the cafe.";
    }
}

public class Cafe {
    private String cafeName;
    private MenuItem menuItem;
    
    public Cafe (String cafeName, MenuItem menuItem) {
        this.cafeName = cafeName;
        this.menuItem = menuItem;
    }
    
    public String operateCafe (Barista barista) {
        return cafeName + " is now open. \n"
                + barista.prepareDrink() + "\n"
                + menuItem.getItemDetails();
# collab-modeling
