
R pipe:
library(magrittr)

    c %>% filter(sites %in% c("fixya.com/cars")) %>% 
      group_by(sites) %>% summarize(imps = sum(impressions),
                                    clks = sum(clicks),
                                    convs = sum(conversions),
                                    cost = sum(media_cost),
                                    cpm = ifelse(imps == 0,'N/A',cost*1000/imps))


R number to currency format:
paste("$",format(sales, big.mark=","),sep="")