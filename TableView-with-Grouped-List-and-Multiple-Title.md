// Creating a UITableViewController with sections in iOS 9
 
select Main.storyboard and delete default ViewController at first of all. next drag TableViewController in Main.storyboard, and does it Embed-in to NavigationController. NavigationController impose as "Is Initial ViewController" in Attributes inspector...

select whole TableViewController and connect it with subClass-TableViewController  in Class, Identity inspector.
select TableView and does "Grouped" in Style, Attributes inspector...
select TableViewCell and write "customReuseIdentifierName" in Identifier, Attributes Inspector. also impose "Basic" in Style, Attributes inspector...

//****************
//  SectionTableViewController.swift

import Foundation
import UIKit

class SectionTableViewController: UITableViewController {
  
  var sections : [Section] = SectionData().getSectionFromData() // this line instead of 0,1,2,3
  
  // var sectiondata = SectionData() // line 0
  //  var sections = [Section]()   // line 1
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    // let secata =  sectiondata.getSectionFromData()  // line 2
    //  sections = secata   // line 3
    
  }
  
  override func numberOfSections(in tableView: UITableView) -> Int {
    
    return sections.count
  }
  
  override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    
    return sections[section].items.count
  }
  
  override func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {
    return sections[section].heading
  }
  
  override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    
    let cell = tableView.dequeueReusableCell(withIdentifier: "sectionsCell", for: indexPath)
    
      cell.textLabel?.text = sections[indexPath.section].items[indexPath.row]
    
    return cell
    
  }
  
}


// ********************************
//  Section.swift

import UIKit
import Foundation

struct Section {
  
  var heading : String
  var items : [String]
  
  init(title: String, objects: [String]) {
    
    heading = title
    items = objects
  }
}

class CalendarEvent : NSObject {
  var title : String
  var dateString : String
  
  init(withTitle t : String, andDateString ds : String) {
    title = t
    dateString = ds
  }
  
  init(withCoder coder : NSCoder) {
    dateString = coder.decodeObject(forKey: "dateString") as! String
    title = coder.decodeObject(forKey: "title") as! String
  }
  
  func encodeWithCoder(coder : NSCoder) {
    coder.encode(dateString, forKey: "dateString")
    coder.encode(title, forKey: "title")
  }
  
}


// ************************************
//  SectionData.swift


import Foundation
import UIKit

class SectionData {
  
  func getSectionFromData() -> [Section] {
    
    var sectionsArray = [Section]()
    
    let animals = Section(title: "Animals", objects: ["Cat", "Bird", "Lion"])
     let vahicles = Section(title: "Vehicles", objects: ["Car", "Truck", "MotorCycle", "Train"])
    let movies = Section(title: "Movies", objects: ["Million Doller Baby", "Blood Diamonds", "Lie of Body", "Titanic", "A Beautiful Mind", "Shutter Island"])
    sectionsArray.append(animals)
    sectionsArray.append(vahicles)
    sectionsArray.append(movies)
    
    return sectionsArray
    
  }
}
