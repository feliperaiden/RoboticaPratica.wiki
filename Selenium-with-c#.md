Welcome to the Selenium with c#

            //Data time and click
            {
            var query = driver.FindElement(By.Id("..."));
            DateTime y = DateTime.Today;
            query.SendKeys(y.ToString());
            new WebDriverWait(driver, TimeSpan.FromSeconds(5)).Until(ExpectedConditions.ElementToBeClickable(By.ClassName("rcToday"))).Click();
            }
