#!/bin/bash

FILE_PATH="~/centraldisplay/futurelog.md"

# ANSI Color Codes
GREEN='\033[0;32m'
CYAN='\033[0;36m'
YELLOW='\033[0;33m' 
BOLD='\033[1m'
NC='\033[0m' 

TODAY=$(date "+%Y-%m-%d")
TOMORROW=$(date -d "1 day" "+%Y-%m-%d")
DAY_AFTER=$(date -d "2 days" "+%Y-%m-%d")   
THREEDAYS=$(date -d "3 days" "+%Y-%m-%d")   
FOURDAYS=$(date -d "4 days" "+%Y-%m-%d")    
FIVEDAYS=$(date -d "5 days" "+%Y-%m-%d")    

clear
echo -e "${BOLD}--- FUTURE RADAR ---${NC}"
echo -e "Last Update: $(date +%H:%M)\n"

# TODAY
if grep -q "$TODAY" "$FILE_PATH"; then
    echo -e "${GREEN}${BOLD}[ TODAY ]${NC}"
    grep "$TODAY" "$FILE_PATH" | sed 's/^.*| //'
fi
echo ""
# TOMORROW
if grep -q "$TOMORROW" "$FILE_PATH"; then
    echo -e "${CYAN}${BOLD}[ TOMORROW ]${NC}"
    grep "$TOMORROW" "$FILE_PATH" | sed 's/^.*| //'
fi
echo ""
# DAY AFTER (Day 2)
if grep -q "$DAY_AFTER" "$FILE_PATH"; then
    echo -e "${YELLOW}${BOLD}[ $DAY_AFTER ]${NC}"
    grep "$DAY_AFTER" "$FILE_PATH" | sed 's/^.*| //'
fi
echo ""

# THREE DAYS (Day 3)
if grep -q "$THREEDAYS" "$FILE_PATH"; then
    echo -e "${NC}${BOLD}[ $THREEDAYS ]${NC}"
    grep "$THREEDAYS" "$FILE_PATH" | sed 's/^.*| //'
fi
echo ""
# FOUR DAYS (Day 4)
if grep -q "$FOURDAYS" "$FILE_PATH"; then
    echo -e "${NC}${BOLD}[ $FOURDAYS ]${NC}"
    grep "$FOURDAYS" "$FILE_PATH" | sed 's/^.*| //'
fi
echo ""
# FOUR DAYS (Day 4)
if grep -q "$FIVEDAYS" "$FILE_PATH"; then
    echo -e "${NC}${BOLD}[ $FIVEDAYS ]${NC}"
    grep "$FIVEDAYS" "$FILE_PATH" | sed 's/^.*| //'
fi
