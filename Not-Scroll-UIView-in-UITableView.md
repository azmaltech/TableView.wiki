 let myLabel: UILabel = {
        
        let label = UILabel()
        label.text = "test label"
        label.backgroundColor = .white
        label.font = UIFont.systemFont(ofSize: 30)
        return label
    }()
    
    func setupTestView(){
        
        myLabel.frame = CGRect(x: 20, y: 200, width: 150, height: 40)
        
        view.addSubview(myLabel)
        
    }
    
    override func scrollViewDidScroll(_ scrollView: UIScrollView) {
        myLabel.frame = CGRect(x: 0, y: 50 + tableView.bounds.origin.y, width: myLabel.frame.size.width, height: myLabel.frame.size.height)
    }

https://stackoverflow.com/questions/15316454/ios-prevent-subview-of-tableview-from-scrolling-with-tableview

//    override func scrollViewDidScroll(_ scrollView: UIScrollView) {
//        iv.frame = CGRect(x: ivOrigin.x, y: ivOrigin.y + tableView.bounds.origin.y, width: iv.frame.size.width, height: iv.frame.size.height)
//    }