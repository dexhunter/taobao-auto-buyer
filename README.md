# Taobao Auto Buyer (v2.1 - Refresh Window)

This Tampermokey userscript is designed to automate the process of purchasing a specific item from Taobao at a predetermined time. 

It works by identifying an item within a specified price range in your cart, proceeding to checkout, and submitting the order. This updated version introduces a 5-second aggressive refresh-and-check window on the cart page to maximize the chances of success.

## Features

*   **Scheduled Purchases** Schedules the purchase for a specific time.
*   **Price Range Targeting** Automatically finds and selects an item in your cart based on a minimum and maximum price.
*   **Aggressive Refresh Window** The script will aggressively refresh the cart page for 5 seconds leading up to the target time to ensure it can check out the instant the sale begins.
*   **Automated Checkout** Navigates from the cart to the final order confirmation page.
*   **Automated Order Submission** Confirms and submits the final order.
*   **Dry Run Mode** Allows for safe testing of the script's functionality without actually making a purchase.

## Configuration

Before using the script, you can easily customize its behavior by editing the following variables at the top of the script:

| Variable | Description | Default Value |
| --- | --- | --- |
| `MIN` | The minimum price of the item you want to purchase. | `2000` |
| `MAX` | The maximum price of the item you want to purchase. | `6000` |
| `TARGET_TIME` | The time you want the script to start the buying process, in "HH:MM:SS" format (24-hour local time). | `"20:00:00"` |
| `BUYING_WINDOW_SECONDS` | The duration in seconds for the aggressive refresh and check window. | `5` |
| `START_IN_MS` | Overrides `TARGET_TIME` for quick testing (e.g., `5000` for 5 seconds). Set to `null` to use `TARGET_TIME`. | `null` |
| `START_EARLY_MS` | How early to "wake up" before the target time. | `10000` |
| `DRY_RUN` | Set to `true` for testing. The script will not click checkout or submit. | `false` |
| `AUTO_CHECKOUT` | Set to `true` to automatically proceed to checkout. | `true` |
| `AUTO_SUBMIT` | Set to `true` to automatically submit the order on the confirmation page. | `true` |

## Usage

1.  **Install Tampermonkey** Make sure you have the [Tampermonkey](https://www.tampermonkey.net/) browser extension installed.
2.  **Install the Script** Create a new script in Tampermonkey and paste the provided code.
3.  **Configure the Script** Edit the configuration variables as described above to match your needs.
4.  **Add Item to Cart** Before the scheduled time, make sure the item you want to purchase is in your Taobao cart.
5.  **Navigate to Cart** A few minutes before your set `TARGET_TIME`, navigate to your Taobao cart page (`cart.taobao.com/cart.htm`).
6.  **Let it Run** The script will automatically activate at the scheduled time, find your item, and proceed with the purchase.