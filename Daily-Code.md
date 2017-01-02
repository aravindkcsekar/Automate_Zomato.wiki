Jan 2nd : Actions

package PageObjects

import org.junit.Test
import org.openqa.selenium.By
import org.openqa.selenium.Keys
import org.openqa.selenium.WebElement
import org.openqa.selenium.interactions.Action
import org.openqa.selenium.interactions.Actions

import java.util.concurrent.TimeUnit

/**
 * Created by asapu on 12/17/2016.
 */
class Dummy extends PAGE_Base{
    @Test
    public void test() {
        driver.get("https://sketch.io/sketchpad/")
        WebElement smiley=driver.findElement(By.xpath("//*/div[2]/div[1]/div[2]/span[4]"))
        /*
           click()
           click(webelement)
           clickAndHold()
           clickAndHold(pig)
         */
        smiley.click()
        WebElement pig=driver.findElement(By.xpath("//*/span[20]/canvas"))
        WebElement canvas=driver.findElement(By.xpath("//*/div[2]/div[3]/div/div[2]/div[2]/canvas[3]"))
        Actions act=new Actions(driver);
        act.moveByOffset(pig.getLocation().x,pig.getLocation().y).clickAndHold().moveByOffset(canvas.getLocation().x+10,canvas.getLocation().y+50).click().moveByOffset(250,110).click().release().moveByOffset(250,100).click().perform()
        Thread.sleep(4000)
    }
}
