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
    public void test()
    {
//        WebElement searchField=driver.findElement(By.id("lst-ib"))
//        WebElement searchB=driver.findElement(By.id("_fZl"))
//        //WebElement link1=driver.findElement(By.xpath(".//*/h3[@class='r']/a"));
//
//        Actions builder=new Actions(driver)
//        builder.sendKeys(searchField,"Minnesota").click(searchB).perform()
//        builder.click(driver.findElement(By.xpath(".//*/h3[@class='r']/a"))).perform()

//         driver.get("https://sketch.io/sketchpad/")
//        Thread.sleep(4000)
//        driver.findElement(By.xpath("//*/div[2]/div[1]/div[2]/span[4]")).click()
//         WebElement pig=driver.findElement(By.xpath("//*[@id=\"sk-configure\"]/div[2]/div[2]/div[2]/span[20]/canvas"))
//         WebElement car=driver.findElement(By.xpath("//*[@id=\"sk-configure\"]/div[2]/div[2]/div[2]/span[39]/canvas"))
//         WebElement canvas=driver.findElement(By.xpath("//*/div[2]/div[3]/div/div[2]/div[2]/canvas[3]"))
//        // print "Location:"+x.getLocation().x+"Y:"+x.getLocation().y
//         Actions builder=new Actions(driver)
//         builder.clickAndHold(car).moveByOffset(400,300).release(car).perform()
//         Thread.sleep(10000)

////        driver.get("https://sketch.io/sketchpad/")
//        WebElement canvas=driver.findElement(By.xpath("/html/body/div[2]/div[3]/div/div[2]/div[2]/canvas[3]"))
//        println canvas.getSize()

        driver.get("https://www.zomato.com")
        Thread.sleep(5000)
        WebElement e= driver.findElement(By.id("signin-link"))
        e.click()
        Thread.sleep(2000)
        driver.findElement(By.id("login-email")).click()
        WebElement x=driver.findElement(By.id("ld-remember"))
        println x.isSelected()
        x.click()
        println x.isSelected()


//        List<WebElement> listInput=driver.findElements(By.tagName("*"))
//
//        for(WebElement e:listInput)
//        {
//            println "*"+e.getTagName()+"*"+e.getAttribute("value")
////            if(e.getAttribute("value").contains("I'm Feeling"))
////            {
////                e.click()
////                break
////            }
//        }



//        searchBar.sendKeys("Minnesota")
//        WebElement searchB=driver.findElement(By.xpath("//*[@id=\"_fZl\"]/span"))
//        searchB.click()
//        println searchBar.getText()
//        searchBar.click()
//        searchB.sendKeys("Michigan")
//        Thread.sleep(3000)

//
//
//        Actions act=new Actions(driver)
//        act.click(searchB).perform()
//        Thread.sleep(3000)
//        WebElement linkM=driver.findElement(By.partialLinkText("Minnesota"))
//        act.click(li).perform()
//          driver.get("https://www.zomato.com/twin-cities")
//          driver.manage().timeouts().pageLoadTimeout(30,TimeUnit.SECONDS)
//          driver.manage().timeouts().implicitlyWait(30,TimeUnit.SECONDS)
//          //Thread.sleep(5000)
//         // driver.findElement(By.xpath(".//*[@id='location_pretext']/div[1]/span[3]/i")).click()//sendKeys("Houston")
//        driver.findElement(By.id("location_input")).sendKeys("Houston");
//        Thread.sleep(5000)
    }

    void clickOnMoreGoogleApps()
    {
        WebElement more=driver.findElement(By.xpath("//*[@id=\"gbwa\"]/div[2]/a[1]"))
        println "IsDisplayed:"+more.isDisplayed()
        if(more.isDisplayed())
        {
            println "In If block"
            more.click()
        }
        else
        {
            driver.findElement(By.xpath("//*[@id=\"gbwa\"]/div[1]/a")).click()
            Thread.sleep(1000)
            more.click()
        }

        Thread.sleep(4000)
    }
}
